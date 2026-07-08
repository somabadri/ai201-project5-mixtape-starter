# Mixtape — Codebase Map

## AI Usage

I used Claude Code (Sonnet 5) as a pair-debugging partner throughout — mainly for codebase navigation and verifying hypotheses by execution, not for guessing at bugs from the plain-language reports alone.

**Navigation:** For the initial codebase map, I had it read every route, service, and model file and trace how a request actually flows through routes → services → models before touching any bug. For each of the 5 issues, the workflow was: start from the file the README pointed to, read the specific function responsible, and follow only the calls that function actually makes — not jump straight to "the bug is probably X."

**Debugging:** Before writing any fix, we reproduced each bug first — via the existing failing pytest cases where they existed (Issues #1, #3, #5), or a short Python script run against an in-memory/seeded DB where they didn't (Issues #2, #4). For Issue #3 we also reproduced against the real `flask run` server with real seeded data over HTTP, matching the reporter's exact steps. Only after reproducing and tracing the root cause line-by-line did we write the fix, then re-ran the tests plus manual boundary checks (e.g., the opposite side of each day-boundary condition) before committing.

**Where it helped, and where I had to verify myself / push back:**
- For Issue #2 (the feed cutoff), the tool flagged that the fix wasn't a mechanical one-line correction but a design choice — rolling window vs. calendar-day cutoff — and asked me to decide rather than picking silently. I chose calendar-day (UTC), matching the precedent already used in `streak_service.py`.
- Issue #3 is the case where the AI's first explanation was genuinely incomplete. Its first hypothesis — "the join fans out into duplicate rows" — was plausible just from reading the code, but when we actually ran `search_songs()` against seeded data (and the real server), there were no duplicates at all. Rather than accepting "no bug" at face value, we dug into why: running the identical join through SQLAlchemy's legacy `Query` API vs. the modern `select()` API showed the legacy API was silently auto-deduplicating results, masking a real (if currently invisible) defect. That distinction only came from actually executing the code two different ways, not from reading the query more carefully. I made the final call on the fix itself — remove the vestigial join outright rather than just adding `.distinct()`.
- I made the scope decision (fix all 5 issues rather than the minimum 3) and reviewed every root-cause write-up and commit message before committing each fix myself.

## Overview

Mixtape is a small Flask + SQLAlchemy app organized as: **routes** (thin HTTP layer) → **services** (business logic) → **models** (SQLAlchemy ORM). There's no separate DB migration tool — `app.py` calls `db.create_all()` on startup, and `seed_data.py` does a `drop_all()`/`create_all()`/re-seed for local development. SQLite is the default backend (`mixtape.db`), overridable via `DATABASE_URL`.

## Main files

- **`app.py`** — Application factory (`create_app`). Owns the single `db = SQLAlchemy()` instance, sets config (DB URI, secret key), imports and registers the four blueprints, and creates tables. Blueprint imports happen *inside* `create_app()`, not at module scope — this avoids a circular import, since `routes/*.py` import from `services/*.py`, which import `from app import db`.

- **`models.py`** — All 7 SQLAlchemy models plus 3 association tables. Every model uses a `String(36)` UUID primary key (via `generate_uuid()`) rather than autoincrementing integers, and every model exposes a hand-written `to_dict()` — there's no serialization library (e.g. marshmallow); routes just call `.to_dict()` and `jsonify()` it.
  - `User` — has `listening_streak` / `last_listened_at` columns living directly on the user row (no separate Streak model). `friends` is a **self-referential many-to-many** through the `friendships` table, keyed by `primaryjoin`/`secondaryjoin` on the same column.
  - `Song` — `shared_by` (FK to User) and `share_note` capture the "share" concept directly on the song; there's no separate Share model.
  - `Tag`, `song_tags` — plain many-to-many between Song and Tag.
  - `ListeningEvent` — one row per (user, song, timestamp) play; this is what streaks and feeds are computed from.
  - `Rating` — one row per (user, song), enforced by a `UniqueConstraint`, so rating twice updates in place rather than creating a second row.
  - `Playlist` + `playlist_entries` — the playlist/song many-to-many is **not** a plain join table; it carries extra columns (`position`, `added_by`, `added_at`). That's how playlist ordering and "who added this song" are tracked without a dedicated `PlaylistSong` model class.
  - `Notification` — generic `notification_type` + `body` string, addressed to a single `user_id` (the recipient).

- **`routes/`** — One blueprint per resource, registered under a URL prefix in `app.py` (`/songs`, `/playlists`, `/users`, `/feed`). Every route follows the same shape: pull params from `request`, do presence validation (`400` if missing), call exactly one service function, catch `ValueError` and turn it into a `404`/`400` JSON error. No route touches the DB directly except `routes/users.py:get_user`, which does a plain `db.session.get(User, ...)` lookup since there's no service function for a bare user fetch.

- **`services/`** — Business logic, one module per feature area. This is also where all 5 known bugs live (per `README.md`), each pinned to exactly one file: `streak_service.py`, `feed_service.py`, `search_service.py`, `notification_service.py`, `playlist_service.py`.

- **`seed_data.py`** — Builds 5 users with an explicit friendship graph, 25 songs split into no-tag/one-tag/multi-tag groups, 3 playlists, and a mix of recent (minutes-old) and older (hours/days-old) `ListeningEvent`s. The song tag-count grouping and the recent-vs-old event split are deliberately shaped to exercise the search-duplication and listening-now-recency issues.

- **`tests/`** — One file per buggy service (`test_streaks.py`, `test_search.py`, `test_playlists.py`); each uses an in-memory SQLite `app` fixture and asserts the *intended* behavior, with comments noting what the current buggy output is (e.g. `assert len(songs) == 5  # Bug causes this to return 4`). There's no test file for `feed_service.py` or `notification_service.py` — those two bugs are only described in the README, not encoded in a failing test.

## Data flow — adding a song to a playlist (and the notification it triggers)

`POST /playlists/<playlist_id>/songs` in `routes/playlists.py:add_song` reads `song_id` and `added_by` from the JSON body, then calls `notification_service.add_to_playlist(playlist_id, song_id, added_by)`.

Inside `add_to_playlist` (`services/notification_service.py`):
1. It looks up the `Song`, the adding `User`, and the `Playlist`, raising `ValueError` (→ `400` at the route) if any is missing.
2. It does a local `from models import Playlist` and `from services.playlist_service import get_playlist_songs` — a deliberate *in-function* import rather than a module-level one, again to sidestep a circular import (`playlist_service` doesn't import `notification_service`, but the reverse would be fine too; this local import is just defensive style consistent with `app.py`'s pattern).
3. If the song isn't already in `playlist.songs`, it appends it (SQLAlchemy handles the `playlist_entries` insert) and commits.
4. If the person adding the song isn't the song's original sharer, it calls `create_notification(user_id=song.shared_by, notification_type="song_added_to_playlist", body=...)`, which inserts a `Notification` row for the sharer.

So sharing→playlist-add→notify is a real, working chain: route → service → `create_notification` → new `Notification` row, later surfaced via `GET /users/<id>/notifications` → `get_notifications()`.

**Contrast — rating a song does *not* notify anyone**, even though the function that does it lives in `notification_service.py`. `POST /songs/<song_id>/rate` → `routes/songs.py:rate` → `notification_service.rate_song(user_id, song_id, score)`. That function validates the score, finds-or-creates a `Rating` row (upsert via the `UniqueConstraint` on `(user_id, song_id)`), commits, and returns — it never calls `create_notification`. This matches the README's Issue #4 ("notified when added to playlist but not when rated"): the notification call is simply missing from `rate_song`, even though the module is otherwise responsible for exactly this kind of thing and `create_notification` is one function-call away.

## Patterns noticed

- **Routes are pure translation layers.** Every route: parse request → call one service function → map `ValueError` to an HTTP error. No business logic, no direct model mutation (except the one plain lookup in `routes/users.py`). All "does this exist" checking (`ValueError(f"{X} {id} not found")`) lives in services, and routes never need to know *why* something failed, just that it did.
- **Services own all DB session use.** `db.session.get/query/add/commit` only ever appear in `services/*.py` (and `seed_data.py`/tests). Routes and models never call `db.session` directly.
- **Circular imports are avoided by deferring, not restructuring.** Both `app.py` (blueprint imports inside `create_app`) and `notification_service.add_to_playlist` (local imports inside the function) push imports to call-time rather than introducing a shared "core" module. This is a repeated, intentional pattern rather than an accident in one spot.
- **Association tables scale in complexity with what they need to track.** `friendships` and `song_tags` are bare `(id, id)` join tables; `playlist_entries` adds `position`/`added_by`/`added_at` because playlists need ordering and provenance that a plain many-to-many can't express — there's no separate model class for it, just a richer `db.Table`.
- **Serialization is manual and consistent.** Every model defines its own `to_dict()`; nothing is auto-serialized, and relationships are flattened deliberately (e.g. `Song.to_dict()` reduces `self.tags` to a list of tag name strings, not full objects).
- **The join in `search_songs` fanned out rows.** `search_service.search_songs` did `Song.outerjoin(song_tags, ...)` and then `.all()` on `Song` without `.distinct()` — a song with N tags matched the join N times. This didn't visibly duplicate results (SQLAlchemy's legacy `Query` API happens to auto-dedupe full entities), but the fan-out was real at the SQL level and the join was unused by the filter anyway. Fixed in Issue #3 (see Root Cause Analyses) by removing the join.
- **Docstring vs. implementation drifted in two places.** `playlist_service.get_playlist_songs` was documented as returning "all songs" in position order but sliced off the last element (`songs[:-1]`) — fixed in Issue #5. `streak_service.update_listening_streak` documented "listened yesterday → increment" but the actual `elif` also required `today.weekday() != 6`, skipping the increment on Sundays — fixed in Issue #1. Worth remembering as a class of bug: check the docstring against the return statement, not just the happy-path logic.
- **Tests double as bug specs.** Rather than only asserting current behavior, the three existing test files assert the *intended* behavior and annotate the mismatch in a comment (e.g. `# Bug causes this to be 3`). `feed_service` and `notification_service` have no such tests — their bugs are only described in prose in the README, not pinned down by a failing assertion.

## Root Cause Analyses

### Issue #1 — My listening streak keeps resetting

**Reproduced:** `tests/test_streaks.py::test_streak_increments_on_sunday` failed before the fix — listening Saturday then Sunday asserted streak `2`, got `1`.

**Root cause navigation:** README pointed at `streak_service.py`. Read `update_listening_streak`, the only function that mutates `listening_streak`. The consecutive-day branch was `elif days_since_last == 1 and today.weekday() != 6:` — the extra `weekday() != 6` clause was the tell, since streak continuation should only depend on the day gap.

**Root cause:** `weekday()` returns `6` for Sunday, so that clause evaluated `False` exactly on Sundays, routing legitimate one-day-gap updates into the `else` (reset) branch instead of incrementing.

**Fix & side-effect check:** Removed the `and today.weekday() != 6` clause. All 5 tests in `test_streaks.py` now pass. Manually verified the other boundary — a real skipped day landing on a Sunday still resets to 1. Grepped for other callers of `update_listening_streak`/`listening_streak`; only `record_listening_event` uses it.

### Issue #2 — Friends Listening Now shows people from yesterday

**Reproduced:** No existing test for this service, so I wrote a manual repro: a friend listens 10 hours ago (last night), then `get_friends_listening_now` is called (this morning) — the friend showed up in the results.

**Root cause navigation:** README pointed at `feed_service.py`. Read `get_friends_listening_now`: it builds `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD` and filters `listened_at >= cutoff`, where `RECENT_THRESHOLD = timedelta(hours=24)`.

**Root cause:** The cutoff is a rolling 24-hour window, not a calendar-day boundary — an event stays "current" until exactly 24 hours after it happened, regardless of whether the calendar day has turned over. That's why a listen from last night is still inside the window the next morning, and only drops off "at the same time the next day," matching nova's report.

**Fix & side-effect check:** Replaced the rolling window with a UTC calendar-day cutoff (`datetime(now.year, now.month, now.day, tzinfo=timezone.utc)`), so only events from today (UTC) qualify — consistent with how `streak_service.py` already treats day boundaries elsewhere in the codebase. Verified both sides of the boundary: a listen from just before today's UTC midnight is excluded, while a listen from a few minutes ago is included. `get_activity_feed` (the non-recency-filtered feed) is untouched, and the full test suite still passes aside from the still-open playlist bug (#5).

### Issue #4 — No notification when a friend rates my song

**Reproduced:** No existing test for this service. Manual repro: one user rates another user's song via `rate_song`, then `get_notifications` for the sharer returns `[]` — the rating saves but nothing is queued to notify.

**Root cause navigation:** README pointed at `notification_service.py`. Compared `rate_song` against `add_to_playlist` in the same file, since the latter is the "working" example cited in the issue (playlist-add notifications work fine). `add_to_playlist` ends with a call to `create_notification(...)` when the actor isn't the song's sharer; `rate_song` has no equivalent call anywhere in its body.

**Root cause:** `rate_song` upserts the `Rating` row and commits, but never calls `create_notification`. It's not a wrong condition — the notification call for this event type was simply never written.

**Fix & side-effect check:** Added a `create_notification(user_id=song.shared_by, notification_type="song_rated", ...)` call after the commit, guarded by `song.shared_by != user_id` — mirroring `add_to_playlist`'s exact pattern (notify on every call, skip self-notification). Verified: friend rating → 1 notification; friend re-rating (update path) → notifies again, consistent with `add_to_playlist` notifying on every add regardless of idempotency; self-rating → no notification. Full test suite still passes aside from the still-open playlist bug (#5); the playlist-add notification path is untouched.

### Issue #3 — The same song keeps showing up twice in search

**Reproduced:** `tests/test_search.py` all passed *before* any change, which was itself the interesting finding — the reported behavior didn't reproduce through the code path I expected. I confirmed against the real app too: seeded `mixtape.db`, ran the actual Flask server, and hit `GET /songs/search?q=Anthem` and a broad `?q=a` matching all 13 seeded songs — zero duplicates either way.

**How I found the root cause (including the dead end):** README pointed at `search_service.py`. `search_songs` builds `db.session.query(Song).outerjoin(song_tags, ...).filter(...)`. My first hypothesis was the classic join fan-out: a song with N tags matches the join N times, so a 3-tag song should produce 3 rows. I verified the SQL itself does fan out — executing the compiled statement directly returned 3 raw rows for a 3-tag song — but `search_songs()` still only returned 1 result. That mismatch meant something between the raw SQL and the returned list was deduplicating.

I compared two ways of running the identical join+filter: legacy `db.session.query(Song)...all()` (what the code uses) vs. modern `select(Song)...` executed via `db.session.execute(stmt).scalars().all()` without calling `.unique()`. The legacy form returned 1 result; the modern form returned 3 — reproducing the reported bug exactly. This confirmed the mechanism: SQLAlchemy's legacy `Query` API auto-deduplicates full-entity results by primary key, silently absorbing the join's row fan-out, while the modern `select()`/`Session.execute()` API requires an explicit `.unique()` and returns raw duplicates otherwise.

**The root cause:** The join's row fan-out is real at the SQL level, but it's currently masked because `search_service.py` happens to use the legacy `Query` API, which auto-dedupes. This makes the bug environment/API-style-dependent rather than a stable, currently-visible defect — and it would resurface immediately if this query were ever rewritten in the modern `select()` style (SQLAlchemy's own recommended direction). Separately, and independent of which API style is used: the `outerjoin(song_tags, ...)` serves no purpose in the current query at all — `.filter()` only checks `Song.title`/`Song.artist`, never anything from `song_tags`, and `Song.tags` is populated through its own `lazy="subquery"` relationship regardless of this join. The join was vestigial.

**Fix & side-effect check:** Removed the `outerjoin(song_tags, ...)` entirely (and the now-unused `Tag`/`song_tags` imports), since it did nothing for the filter and was the sole source of the fan-out. This eliminates the defect at the SQL level rather than papering over it with `.distinct()` on a join that shouldn't be there in the first place. Verified: `search_songs()` still returns 1 result for the 3-tag song, and — to prove the fan-out is structurally gone, not just re-masked — re-ran the same query through the modern `select()...scalars().all()` style (no `.unique()`) that previously exposed 3 duplicates; it now also returns 1. Confirmed tags are still correctly attached to results (`['rap', 'hip-hop', 'boom bap']`) via the untouched `Song.tags` relationship. Full suite: 13/13 passing.

### Issue #5 — The last song in a playlist never shows up

**Reproduced:** `tests/test_playlists.py::test_playlist_returns_all_songs` and `test_playlist_returns_songs_in_order` both failed before the fix — a 5-song playlist returned only 4 songs, always missing the last one in position order.

**Root cause navigation:** README pointed at `playlist_service.py`. Read `get_playlist_songs`: it queries `Song` joined to `playlist_entries`, filtered by playlist and ordered ascending by `position` — correct so far. The return line was `[song.to_dict() for song in songs[:-1]]`, which stood out immediately against the function's own docstring ("returns all songs in the playlist... in playlist order").

**Root cause:** The query correctly fetches every song in position order, but the return statement slices off the last element with `songs[:-1]`. Since `position` is assigned incrementally as songs are added, the last element in ascending order is always the most recently added song — matching darius's report that the newest addition is always the one missing, and that adding another song shifts which song gets cut.

**Fix & side-effect check:** Changed `songs[:-1]` to `songs`. All 3 playlist tests pass, including the empty-playlist case (0 songs) which was already covered. Manually verified the boundary not covered by existing tests — a playlist with exactly 1 song, which previously would've returned `[]` under the old slice — now correctly returns that 1 song. Checked other callers of `get_playlist_songs`: only `routes/playlists.py`'s `GET /playlists/<id>/songs` route uses it (a stale unused import in `notification_service.py`'s `add_to_playlist` was left untouched as out of scope). Full suite: 13/13 passing.

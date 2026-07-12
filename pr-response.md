# PR Response Doc — CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end — how you used AI tools during this project -->

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` → `add_to_watchlist()` in `services/watchlist_service.py` to follow the project's `verb_to_noun` convention (matches `add_to_collection()`). Updated the function's docstring summary ("Save a film" → "Add a film") and the one call site in `routes/watchlist/watchlist.py` — both the `import` statement and the invocation inside `add_film()`.
**How I verified:** Ran a project-wide search (`grep -rn "save_to_watchlist" --include="*.py"`) which now returns zero matches; `grep -rn "add_to_watchlist"` confirms exactly three references — the definition plus the import and call in the route. No other module referenced the old name.

## Comment 2 — Deduplication
**What I did:** Followed the `add_to_collection()` pattern from `services/collection_service.py`, which has three layers of protection. (1) Added an `AlreadyInWatchlistError` exception to `services/watchlist_service.py`, mirroring `AlreadyInCollectionError`. (2) In `add_to_watchlist()`, after the film-existence check, I query for an existing `WatchlistEntry` with the same `(user_id, film_id)` and raise `AlreadyInWatchlistError` if one exists — so a duplicate no longer silently creates a second row. (3) Wired the error through the route in `routes/watchlist/watchlist.py`: `add_film()` now wraps the call in a try/except returning **404** for `FilmNotFoundError` and **409 Conflict** for `AlreadyInWatchlistError` (previously it caught nothing, so both cases would have 500'd). (4) Added a DB-level `UniqueConstraint("user_id", "film_id", name="unique_user_film_watchlist")` to `WatchlistEntry` in `models.py`, matching `CollectionEntry`, so a race between two concurrent adds can't bypass the application-level check.
**How I verified:** Wrote and ran an end-to-end script against an in-memory app: the first add succeeds; a second add of the same film raises `AlreadyInWatchlistError` and leaves exactly one row in the table. Exercised the HTTP layer with Flask's test client — first `POST /watchlist/<user>/add` → **201**, duplicate → **409** with the error message, and a nonexistent `film_id` → **404**. All three matched the collection endpoint's behavior.

## Comment 3 — Missing test
**What I did:**
**How I verified:**

## Comment 4 — Default visibility
**My position:**
**Reasoning:**
**Tradeoff acknowledged:**

## Comment 5 — Sort order
**My position:**
**Reasoning:**
**Engagement with reviewer's point:**

## Comment 6 — Rebase
**What conflicted:**
**How I resolved it:**
**How I verified no conflict remains:**

## PR Description
<!-- Written at the end — feature overview, design decisions, manual testing steps -->
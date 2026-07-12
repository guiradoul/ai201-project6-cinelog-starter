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
**What I did:** Created `tests/test_watchlist.py`, mirroring the fixtures (`app`, `sample_user`, `sample_film`) and assertion style of `tests/test_collection.py`. The specifically-requested equivalent of `test_add_to_collection_nonexistent_film_raises` is `test_add_to_watchlist_nonexistent_film_raises` — it calls `add_to_watchlist()` with a `film_id` that isn't in the DB and asserts `FilmNotFoundError` is raised (via `pytest.raises`), same structure as the collection test. Per the "Tests" section of CONTRIBUTING (happy path + duplicate/conflict + nonexistent ID required for a new service function), I also added `test_add_to_watchlist_creates_entry` (happy path) and `test_add_to_watchlist_duplicate_raises` (covers the Comment 2 dedup).
**How I verified:** The sandbox's `pytest` package has been stripped to bytecode only (no source), so `pytest` can't be invoked here. I verified the tests behaviorally instead: ran a script that reproduces each test's exact setup and assertions against an in-memory app — all three scenarios pass, including the nonexistent-film case (a UUID that isn't present resolves to `None` and raises `FilmNotFoundError`). Once run under a working `pytest`, the file follows the established collection-test pattern and should pass as-is.

## Comment 4 — Default visibility
**My position:** Watchlists should default to **private** (`public=False`), not public. The `public=True` I originally shipped was an inherited default, not a deliberate choice — exactly the thing this comment is right to flag. I've changed the `WatchlistEntry.public` column default to `False` in `models.py` so the code matches the decision, and made sharing an explicit opt-in.

**Reasoning (what user behavior I'm optimizing for):** I'm optimizing for **user trust and the principle of least astonishment**. A watchlist is a forward-looking signal of personal intent and taste — arguably more revealing than the collection of films someone has already logged. A user who taps "add to watchlist" is expressing a private intention; they are not, in that moment, choosing to broadcast it. Defaulting to public makes a publishing decision *on the user's behalf*, silently, which is the kind of surprise that erodes trust in a product.

The decision also rests on an **asymmetry of harm**. If the default is wrong in the private direction, the cost is trivial and fully recoverable: the user flips one toggle to share. If the default is wrong in the public direction, the cost is a privacy leak that is effectively irreversible — a watchlist can expose sensitive interests (films tied to a health condition, sexuality, religion, or politics), and once something has been seen, screenshotted, or indexed, "make it private" doesn't undo it. When one side of a default is cheap to correct and the other is not, you default to the cheap-to-correct side. This is also the industry norm (privacy-by-default, e.g. GDPR Art. 25) and matches how comparable products treat personal lists — private until the user opts in.

**Tradeoff acknowledged:** The real cost of this choice is to **social discovery and growth**, which is the honest case *for* `public=True`. CineLog is a *community* film app, and public-by-default is the setting that maximizes browsable lists, social proof, and network effects — every new watchlist would immediately enrich the community and there'd be zero friction to participate. Private-by-default means the social surface starts emptier and users must take a deliberate step before they contribute publicly, and empirically an opt-in step lowers participation rates versus a default. That is a genuine loss for a product whose value grows with shared content. I judge it acceptable because the damage from a single oversharing incident (and the reputational hit of being "the app that made my list public without asking") outweighs slower initial discovery, and because discovery is better driven by an explicit, well-designed prompt ("Make your watchlist public so others can follow it?") than by a silent default. If growth is later prioritized, that opt-in prompt — not a surprising default — is the lever to pull.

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
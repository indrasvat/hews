# Hacker News data flow

## Relevant files

- [client.py](../src/hews/client.py) fetches Firebase feeds and items, queries Algolia, and decides when to use cached data.
- [cache.py](../src/hews/cache.py) stores and retrieves items and ranked section IDs in SQLite. [models/__init__.py](../src/hews/models/__init__.py) converts item JSON into story and comment objects.
- [cli.py](../src/hews/cli.py) renders printed feeds and search results. [tui.py](../src/hews/tui.py) loads feeds, refreshes stories, and walks comment trees.

## Fetching and caching

Every section load first requests the ranked ID list from the Hacker News Firebase v0 API. The client saves the full nonempty list, takes the requested number of IDs, resolves item details concurrently, and returns stories in rank order. The TUI also resolves comment IDs and their replies concurrently through the same item path. Search requests story hits from Algolia and returns them directly without using SQLite.

The default database is `~/.cache/hews/cache.db`. It stores item JSON by ID and ranked ID lists by section, each with a fetch timestamp. The `jobs` alias shares the `job` key. Normal item loads reuse rows up to 30 minutes old. A cache miss or expired item triggers a Firebase item request, and a successful fetch upserts the row. Section timestamps do not limit offline fallback.

**Front-page refresh makes 31 GET requests** when the Top feed returns at least 30 IDs and there are no redirects. The TUI passes `force_refresh=True` and a limit of 30, so the client makes one `/topstories.json` request and 30 concurrent `/item/{id}.json` requests even with a warm item cache. A shorter list costs one GET plus one per ID. If the ranking request fails, no item HTTP requests are made. Opening comments is a separate action.

## Error handling

- A transport failure on the ranking request, such as a timeout, falls back to cached stories among the first requested IDs, skipping missing items. A transport failure on an item request can use a cached copy of any age, including during forced refresh. With no usable fallback, the client raises `HNClientError` and marks itself offline.
- HTTP status errors and malformed responses do not trigger stale fallback. A missing item raises `HNClientError`. The feed batch skips failed items, so a successful ranking request can still produce a partial or empty feed. The TUI skips failed comment fetches and their descendants. Search reports request errors without an offline fallback.
- Cache read and write errors during fetching are handled on a best-effort basis. Cache initialization can still fail while creating the directory or schema. The CLI prints top-level fetch and search errors and exits with status 1. The TUI shows a load error or labels a nonempty feed as cached when the client reports it is offline. Concurrent item requests share the offline flag, so a later successful item request can clear it after another item fell back to cache.

Relevant coverage includes [client tests](../tests/test_client.py) for freshness, forced refresh, offline fallback, and partial batches, [cache tests](../tests/test_cache.py) for persistence, and [TUI tests](../tests/test_tui.py) for refresh and offline status.

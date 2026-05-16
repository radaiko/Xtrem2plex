# Implementation Plan — Xtream → WebDAV Bridge

This plan refines the brief's 11-step build order with deliverables, key files,
test focus, risks, and a review checkpoint per step. Read `analysis.md` first
for design concerns and open questions.

## Ground rules

- Develop on branch `claude/xtream-webdav-bridge-dlkoG`.
- Commit after each numbered step using the exact message in backticks.
- After every step run, all three must pass before moving on:
  `uv run pytest -q && uv run ruff check && uv run mypy --strict src/`.
- Stop after each step for review.
- Every public function in `src/` gets at least one test.

## Phases

| Phase | Steps | Outcome |
|-------|-------|---------|
| A — Foundations | 1–2 | Scaffold, config, naming, sanitiser — all pure, fully tested |
| B — Upstream & catalog | 3–5 | Xtream client, catalog builder, CLI — provider integration |
| C — Serving | 6–9 | WebDAV, byte proxy, scheduler/lifespan, ops endpoints — live server |
| D — Packaging | 10–11 | Dockerfile, compose, README — deployable |

## Data model (target shape for `catalog.py`)

Designed so the in-memory catalog is a single object swapped atomically, so
disabled / stale libraries are first-class, and so **dynamic per-GET account
selection** works — every entry records *all* accounts that carry the item.

```
Catalog
  built_at: datetime
  libraries: dict[str, LibraryNode]      # keyed by the 6 slugs

LibraryNode
  slug: str
  enabled: bool
  kind: Literal["movie", "series"]
  stale: bool
  last_error: str | None
  last_refresh_ok: bool
  last_refresh_at: datetime | None
  entries: list[MovieEntry] | list[SeriesEntry]
  paths: dict[str, PathNode]             # virtual path -> node, for O(1) lookup

ItemSource                               # one upstream location of an item
  account_id: str
  upstream_id: str                       # stream_id (movie) or episode_id
  size_bytes: int | None                 # per-source reported size, if any

MovieEntry
  title, year, tmdb_id, container_extension, category_name
  sources: list[ItemSource]              # >1 when the same movie is on both accounts
  size_bytes: int | None                 # resolved/best size; None -> placeholder

SeriesEntry
  title, year, tmdb_id, category_name
  seasons: dict[int, list[EpisodeEntry]]

EpisodeEntry
  season, episode, title, container_extension
  sources: list[ItemSource]
  size_bytes: int | None
```

`paths` is the index the WebDAV/proxy layers query. Built once per refresh.
The size cache (keyed `(account_id, upstream_id)`) is loaded at startup and
merged into `ItemSource.size_bytes` / `*.size_bytes` on lookup.

Cross-account dedup keeps **one** entry but **unions** its `sources` list, so
the proxy can pick whichever account has a free slot. `account_strategy` only
sets the *order* in which free candidate accounts are tried.

## Per-step detail

### Step 1 — `chore: project scaffold`
- `pyproject.toml` (deps, ruff/mypy/pytest config, `xtream-bridge` + CLI entry
  points), `uv.lock` (see Q3), full directory layout, every module present with
  a role docstring, `__main__.py` stub that exits 0.
- mypy config: `strict = true` for `src/`; add `ignore_missing_imports` /
  module overrides for `apscheduler` if its stubs are incomplete.
- **Test focus:** `python -m xtream_bridge` exits cleanly; package imports.
- **Risk:** `uv.lock` needs index access (Q3).
- **Checkpoint:** layout matches brief; tooling runs green on an empty project.

### Step 2 — `feat: config and naming`
- `config.py` — pydantic-settings (env) + YAML loader, merged into one typed
  `Settings`/`Config`. `libraries.py` — `LIBRARY_SLUGS` constant + priority
  tuple `kids-movies > kids-tv > anime-movies > anime-tv > movies > tv`.
  `naming.py` — component sanitiser + movie/episode path builders.
  `url_sanitizer.py` — strip `password=` from queries, mask `/user/pass/` path
  segments.
- `config/config.example.yaml` — complete, matches the brief's schema.
- **Test focus:** `test_naming.py`, `test_url_sanitizer.py`, config parsing of
  the example file. Umlauts preserved; illegal/control chars stripped;
  zero-padded `s01e07`; `tmdb-`/`(Year)` segments omitted when absent;
  `group_by_category` path shape.
- **Checkpoint:** naming + sanitiser are pure and exhaustively tested.

### Step 3 — `feat: xtream client`
- `xtream_client.py` — one `httpx.AsyncClient` per account (reused;
  `limits=Limits(max_connections=4, max_keepalive_connections=2)`), all six
  actions, defensive coercion (tmdb field variants, year types, missing
  `container_extension` → `mkv`, dict/array/`{}` responses, HTML-as-200 →
  explicit exception). 60 s build timeout, 10 s proxy timeout.
- **Per-account `StreamSlot`** (`asyncio.Semaphore(1)`) lives here or in a small
  shared module; every upstream call (API and byte-proxy) acquires it. API
  calls consume the slot, so the client exposes a slot-acquiring wrapper and
  callers never bypass it.
- Fixtures in `tests/fixtures/` synthesised with the quirks baked in.
- **Test focus:** `test_xtream_client.py` — every quirk via `respx`; slot is
  held for the duration of a call and released after.
- **Checkpoint:** client tolerates all documented malformed inputs; slot
  serialises calls on one account.

### Step 4 — `feat: catalog builder`
- `catalog.py` — category matching (ID exact / name substring / `/regex/`),
  multi-library conflict resolution by priority + WARNING log, build algorithm,
  per-library dedup (tmdb_id → normalised `(title, year)`) that **unions
  `sources`** across accounts, per-library failure isolation + `stale`.
  `persistence.py` — atomic JSON read/write, corrupt-file rename to
  `.broken-{ts}`.
- **Serial-per-account fetching:** all API calls go through the per-account
  slot; the two accounts build in parallel, calls within one account are
  serialised. `get_series_info` runs one series at a time per account (no
  fan-out semaphore > 1). Slot acquired per-call so playback can interleave.
- `account_strategy` is recorded on the catalog as the candidate-ordering hint
  for the proxy — it no longer assigns accounts at build time.
- **Test focus:** `test_catalog_dedup.py`, `test_category_matching.py`,
  `test_library_isolation.py` — dedup keys, `sources` union across accounts,
  normalisation (match-only diacritic strip, display keeps umlauts), conflict
  priority, one library failing leaves others intact.
- **Checkpoint:** builder is deterministic and isolated; cross-account dups
  produce one entry with two `sources`; persistence round-trips.

### Step 5 — `feat: cli`
- `cli.py` — Typer app: `categories` (rich table, `--grep`/`-i`/`--account`/
  `--kind`), `validate-config` (unmatched IDs, zero-match patterns, conflicts,
  estimated counts; exit 0/1), plus `refresh` and `catalog` (HTTP to localhost).
- **Test focus:** `test_cli_categories.py`, `test_cli_validate_config.py`.
- **Checkpoint:** discovery flow (`categories`, `validate-config`) usable.

### Step 6 — `feat: webdav`
- `webdav.py` — `OPTIONS`, `PROPFIND` (Depth 0/1, RFC 4918 XML, `xmlns:D="DAV:"`,
  207 multistatus), directory HTML index, write verbs → 403. `auth.py` — basic
  auth dependency, 401 + `WWW-Authenticate` realm.
- Routing note: register custom verbs via Starlette routes with explicit
  `methods=[...]` on a catch-all `/{path:path}`.
- **Test focus:** `test_webdav_propfind.py` — XML well-formedness, namespaces,
  Depth handling, file vs collection, missing-path 207/404, placeholder vs
  resolved `getcontentlength`; auth tests.
- **Checkpoint:** `PROPFIND /` returns 207 with enabled libraries.

### Step 7 — `feat: byte proxy`
- `proxy.py` — `GET` (stream via `aiter_bytes`, forward `Range` verbatim,
  mirror status/headers, 5xx/timeout → 502, 404 → 404 + `upstream_item_missing`,
  client-disconnect closes upstream), `HEAD` (size cache → upstream HEAD →
  cache on disk). Never buffer full body.
- **Dynamic account selection:** for each request, iterate the entry's
  `sources` in `account_strategy` order, try to acquire that account's slot
  non-blocking; use the first that succeeds. If none is free, return `503` with
  `Retry-After`. Hold the slot for the whole streamed response; release it in a
  `finally` (and on client disconnect).
- **Test focus:** `test_proxy_range.py` via `respx` — Range forwarding, 206 +
  `Content-Range` mirroring, full-file 200, disconnect cancels upstream and
  releases the slot, 502/404 paths, all-slots-busy → 503, multi-source entry
  picks the free account.
- **Checkpoint:** a Range GET streams 206 with a single upstream request; a
  second concurrent GET uses the other account; a third gets 503.

### Step 8 — `feat: scheduler and lifespan`
- `scheduler.py` — apscheduler cron (`BRIDGE_CATALOG_REFRESH_CRON`). `main.py`
  lifespan: load persisted catalog → serve → background refresh; startup
  backoff (5s/15s/45s/2m/5m, then exit non-zero); serve-from-cache path.
- **Test focus:** integration — app boots and serves `PROPFIND` from a
  pre-seeded catalog file.
- **Checkpoint:** boot + scheduled refresh wired; failure modes honoured.

### Step 9 — `feat: ops endpoints`
- `/healthz` (200/503 + brief's body schema), `/metrics` (Prometheus,
  `xtream_bridge_` prefix), `POST /admin/refresh` (202 + job id, background),
  `GET /admin/categories` (live fetch), `GET /admin/catalog` (inspect).
  `metrics.py`, `logging_setup.py` (structlog JSON).
- **Test focus:** endpoint tests for each.
- **Checkpoint:** observability complete.

### Step 10 — `chore: dockerfile and compose`
- Multi-stage `Dockerfile` (builder: `uv sync --frozen --no-dev`; runtime:
  non-root `bridge` uid 1000, pure-Python healthcheck, `CMD python -m
  xtream_bridge`). `.dockerignore`, `docker-compose.example.yml`,
  `rclone.conf` snippet for the README.
- **Checkpoint:** image builds; healthcheck script valid.

### Step 11 — `docs: readme`
- Full `README.md`: summary, ASCII diagram, discovery-flow walkthrough, rclone
  setup (`rclone obscure`), Plex setup (6 libraries, types, TMDb agent),
  operational notes (2 concurrent max, URL rotation, rebuild timing, don't
  expose externally), troubleshooting.
- **Checkpoint:** `docker compose up -d` deployable against a filled config.

## Cross-cutting technical decisions

- **WebDAV verb routing:** Starlette `Route(path, handler, methods=["PROPFIND",
  ...])` on a catch-all; FastAPI's decorator sugar doesn't cover `PROPFIND`.
- **Atomic swap:** `app.state.catalog = new_catalog` — a single attribute
  rebind is atomic under the GIL; readers always see a complete catalog.
- **No global mutable state** except that catalog reference and the
  per-account `StreamSlot` semaphores (their `Semaphore(1)` state is the
  intended shared concurrency primitive — created once at startup, never
  rebound, shared by build / `HEAD` / proxy).
- **Per-account slot:** `dict[account_id, asyncio.Semaphore(1)]`. Every upstream
  HTTP call acquires the relevant slot; build acquires per-call, the proxy
  holds it for the response lifetime. Models the provider's 1-stream limit.
- **mypy --strict:** expect to add per-module import-ignore overrides for
  `apscheduler` (and any other untyped dep) — keep these minimal and listed in
  `pyproject.toml`.
- **All I/O async**; no blocking calls in request handlers (incl. disk reads of
  the size cache — guard with a small in-memory copy refreshed on write).
- **Logging:** structlog JSON only, no `print`. Range GETs at DEBUG, others at
  INFO. Every logged URL passes through `url_sanitizer`.

## Definition of done (verification checklist)

- [ ] `docker compose up -d` brings up bridge + rclone.
- [ ] `curl -u plex:changeme -X PROPFIND http://localhost:8000/` → 207 with
      enabled library dirs.
- [ ] `curl -u plex:changeme http://localhost:8000/healthz` → 200 once built.
- [ ] Plex scans `/mnt/iptv-vod/movies/` and matches with TMDb IDs present.
- [ ] A playback request yields 206 + streaming bytes + a single upstream
      request in logs.
- [ ] `uv run pytest -q && uv run ruff check && uv run mypy --strict src/` clean.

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

`paths` is the index the WebDAV/proxy layers query, built once per refresh:

```
PathNode
  path: str
  kind: Literal["dir", "file"]
  children: list[str]                    # child paths; [] for files
  entry: MovieEntry | EpisodeEntry | None  # set for file nodes
  size_bytes: int | None                 # file nodes only
```

Every directory node stores `children` explicitly so `PROPFIND` Depth 1 is
O(children), never a prefix scan of the whole catalog.

`size_bytes` is **resolved at build time** (see Step 4), not lazily — the size
cache (keyed `(account_id, upstream_id)`) is the persistent store of resolved
sizes and is consulted first so only new items are probed.

Cross-account dedup keeps **one** entry but **unions** its `sources` list, so
the proxy can pick whichever account has a free slot. `account_strategy` only
sets the *order* in which free candidate accounts are tried.

## Concurrency model — the per-account slot

The provider allows **1 concurrent stream per account**. A single rclone
playback, however, issues **several concurrent HTTP requests** for one file
(header probe, tail/moov probe, read-ahead downloaders). The bridge must not
mistake those for competing streams. One `AccountSlots` manager owns all of it:

- **State:** per account, `active: dict[file_path, int]` — a refcount of
  in-flight requests per file currently served on that account. Mutated only
  under one `asyncio.Lock`; critical sections contain no `await`.
- **Acquire for a GET (`entry`):**
  1. Candidate accounts = `entry.sources` account ids, in `account_strategy`
     order.
  2. If the file is **already active** on a candidate account → reuse it,
     increment the refcount. (Same-file concurrent connections collapse onto
     one account = one upstream stream.)
  3. Else claim a candidate account with **no active files**.
  4. None free → caller returns `503` + `Retry-After`. The proxy uses this
     **non-blocking** form.
- **Acquire for build / size `HEAD`:** the **blocking** form — `await`s a free
  slot on the target account, with a multi-minute timeout; on timeout the API
  call fails and per-library isolation marks the library `stale`.
- **Release:** decrement the refcount; at zero, drop the file; the account is
  free when it has no active files. Release is **idempotent** and runs in the
  streaming generator's `finally`, so a client disconnect (`GeneratorExit`)
  frees the slot exactly once.

Guarantees: 2 different files always reach 2 accounts when each is on a free
one; N concurrent connections to the *same* file never self-deadlock; and build
API calls never run on an account that is mid-playback.

## Per-step detail

### Step 1 — `chore: project scaffold`
- `pyproject.toml` (deps, ruff/mypy/pytest config, `xtream-bridge` + CLI entry
  points), `uv.lock` (see Q1), full directory layout, every module present with
  a role docstring, `__main__.py` stub that exits 0.
- mypy config: `strict = true` for `src/`; add `ignore_missing_imports` /
  module overrides for `apscheduler` if its stubs are incomplete.
- **Test focus:** `python -m xtream_bridge` exits cleanly; package imports.
- **Risk:** `uv.lock` needs index access (Q1).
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
- **`AccountSlots` manager** (see Concurrency model) lives in a small shared
  module; the client never issues an upstream call without holding a slot, and
  exposes only slot-acquiring methods so no caller can bypass it.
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
- **Serial per account, parallel across accounts:** every API call holds the
  blocking slot; calls within one account serialise, the two accounts build
  concurrently. The slot is acquired per call so playback interleaves.
- **Incremental series refresh:** carry forward the previous catalog's episode
  data; call `get_series_info` only for series whose `series_id` is new or
  whose `last_modified` / episode count changed — avoids a 1–3 h full rebuild.
- **Build-time size resolution:** for every entry source not already in
  `size_cache.json`, issue an upstream `HEAD` (through the slot) and store the
  resolved `Content-Length`. Sizes are thus correct before Plex's first scan;
  the 4 GiB placeholder is used only for sources whose `HEAD` failed (logged,
  retried next build).
- `account_strategy` is recorded on the catalog as the proxy's
  candidate-ordering hint — it does not assign accounts at build time.
- **Test focus:** `test_catalog_dedup.py`, `test_category_matching.py`,
  `test_library_isolation.py`, `test_incremental_refresh.py` — dedup keys,
  `sources` union across accounts, normalisation (match-only diacritic strip,
  display keeps umlauts), conflict priority, one library failing leaves others
  intact, unchanged series skip `get_series_info`, a size-cache hit avoids
  `HEAD`.
- **Checkpoint:** builder is deterministic and isolated; cross-account dups
  produce one entry with two `sources`; a second build re-probes nothing;
  persistence round-trips.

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
- Depth 1 lists `PathNode.children` directly — no prefix scan. `getcontentlength`
  comes from the build-resolved catalog (placeholder only for `HEAD`-failed
  items). The `DAV:` header advertises `1` only (no `LOCK`).
- Routing note: register custom verbs via Starlette routes with explicit
  `methods=[...]` on a catch-all `/{path:path}`.
- **Test focus:** `test_webdav_propfind.py` — XML well-formedness, namespaces,
  Depth handling, file vs collection, missing-path 207/404, `getcontentlength`
  from catalog; auth tests.
- **Checkpoint:** `PROPFIND /` returns 207 with enabled libraries.

### Step 7 — `feat: byte proxy`
- `proxy.py` — `GET` (stream via `aiter_bytes`, forward `Range` verbatim,
  mirror status/headers, 5xx/timeout → 502, 404 → 404 + `upstream_item_missing`,
  client-disconnect closes upstream), `HEAD` (catalog/size-cache → fall back to
  a transient upstream `HEAD`). Never buffer the full body.
- **Slot handling:** acquire the file's slot via `AccountSlots` (non-blocking)
  *before* opening upstream; if no candidate account is free return `503` +
  `Retry-After`. Concurrent requests for the *same* file reuse the account
  already serving it and **must never 503 each other**. The upstream `httpx`
  stream is opened and the slot released inside the `StreamingResponse`
  generator's `try/finally`, so normal completion *and* client disconnect
  (`GeneratorExit`) each release exactly once (idempotent release).
- **Test focus:** `test_proxy_range.py` via `respx` — Range forwarding, 206 +
  `Content-Range` mirroring, full-file 200, disconnect cancels upstream and
  releases the slot, 502/404 paths, two concurrent GETs for the *same* file
  share one account (no 503), two GETs for *different* files use both accounts,
  a third different-file GET gets 503.
- **Checkpoint:** same-file concurrency never self-deadlocks; different-file
  concurrency uses both accounts; the slot is always released.

### Step 8 — `feat: scheduler and lifespan`
- `scheduler.py` — apscheduler cron (`BRIDGE_CATALOG_REFRESH_CRON`). `main.py`
  lifespan: load persisted catalog → serve → background refresh; startup
  backoff (5s/15s/45s/2m/5m, then exit non-zero); serve-from-cache path.
- **Test focus:** integration — app boots and serves `PROPFIND` from a
  pre-seeded catalog file.
- **Checkpoint:** boot + scheduled refresh wired; failure modes honoured.

### Step 9 — `feat: ops endpoints`
- `/healthz` (200/503 + brief's body schema, **unauthenticated** — see
  analysis §6), `/metrics` (Prometheus, behind auth,
  `xtream_bridge_` prefix), `POST /admin/refresh` (202 + job id, background),
  `GET /admin/categories` (live fetch), `GET /admin/catalog` (inspect).
  `metrics.py`, `logging_setup.py` (structlog JSON).
- **Test focus:** endpoint tests for each.
- **Checkpoint:** observability complete.

### Step 10 — `chore: dockerfile and compose`
- Multi-stage `Dockerfile` (builder: `uv sync --frozen --no-dev`; runtime:
  non-root `bridge` uid 1000, pure-Python healthcheck against the
  **unauthenticated** `/healthz`, `CMD python -m xtream_bridge`).
  `.dockerignore`, `docker-compose.example.yml`, `rclone.conf` snippet.
- Compose: `start_period` generous (the cold first build resolves sizes via
  `HEAD` and can take many minutes) so `depends_on: service_healthy` does not
  trip before it finishes; README documents tuning it down once a cache exists.
- README rclone notes cover `--vfs-cache-mode full` and tuning to keep per-file
  connection counts low (see analysis Q2).
- **Checkpoint:** image builds; healthcheck script returns 0 against a healthy
  container.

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
- **No global mutable state** except the catalog reference and the single
  `AccountSlots` manager (created once at startup, never rebound).
- **Slot accounting:** the `AccountSlots` manager (see Concurrency model) is the
  one concurrency primitive — shared by build, request `HEAD`, and proxy. It
  accounts by `(account, file)`, never by raw HTTP request, so same-file
  concurrent connections never self-deadlock.
- **Size cache:** an in-memory dict is the read path; writes (build-time, plus
  rare request-time `HEAD` misses) go through one `asyncio.Lock` and an atomic
  temp-file rename so concurrent writers cannot clobber `size_cache.json`.
- **mypy --strict:** expect per-module import-ignore overrides for `apscheduler`
  (and any other untyped dep) — keep minimal and listed in `pyproject.toml`.
- **All I/O async**; no blocking calls in request handlers.
- **Logging:** structlog JSON only, no `print`. Range GETs at DEBUG, others at
  INFO. Every logged URL passes through `url_sanitizer`.

## Definition of done (verification checklist)

- [ ] `docker compose up -d` brings up bridge + rclone.
- [ ] `curl -u plex:changeme -X PROPFIND http://localhost:8000/` → 207 with
      enabled library dirs.
- [ ] `curl http://localhost:8000/healthz` (no auth) → 200 once built.
- [ ] Plex scans `/mnt/iptv-vod/movies/` and matches with TMDb IDs present.
- [ ] A playback request yields 206 + streaming bytes.
- [ ] Multiple concurrent Range requests for one file never 503 each other.
- [ ] Two concurrent playbacks of different items succeed; a third that needs
      an occupied account returns 503.
- [ ] A second catalog build re-probes no sizes already in `size_cache.json`.
- [ ] `uv run pytest -q && uv run ruff check && uv run mypy --strict src/` clean.

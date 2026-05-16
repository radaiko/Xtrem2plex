# Concept Analysis — Xtream → WebDAV Bridge

## One-line summary

A read-only WebDAV server that presents an Xtream Codes IPTV provider's VOD
catalog (movies + series) as a Plex-friendly virtual filesystem, proxying video
bytes on demand from the upstream provider via HTTP Range requests. Intended to
be mounted by `rclone mount` so Plex scans it as an ordinary media library.

## Is the approach sound?

Yes — the core architecture is well-grounded:

- **WebDAV → `rclone mount` → Plex** is a proven pattern. rclone's VFS cache
  handles the impedance mismatch between Plex's scan/seek behaviour and a
  remote source. Plex direct-plays files it sees as local.
- **Byte proxying via Range** works because Xtream `movie/` and `series/`
  playback URLs honour `Range` and return `Content-Length` on `HEAD`. The
  bridge never stores video — it is a translation layer only.
- **Catalog built from `player_api.php` JSON**, persisted to disk, served from
  memory. Standard build-once / serve-many design.

The brief is unusually complete. The build order, module layout, test matrix,
and failure modes are all specified. Most of the implementation risk is in
defensive parsing of a flaky upstream, not in architecture.

## Strengths of the brief

- Per-library failure isolation and `stale` flagging — keeps a bad provider
  response from blanking the whole library.
- Atomic catalog swap + atomic on-disk persistence (`.tmp` → `fsync` → rename).
- Serve-from-cache-on-startup so a provider outage doesn't block boot.
- Credential sanitisation centralised in one module, used everywhere a URL is
  logged.
- Discovery tooling (`categories`, `validate-config`) lets the operator verify
  category matches before committing to a full build.

## Design concerns / gaps to flag

Items 1–6 required design decisions; those decisions are now baked into
`plan.md`. Items 7+ are minor caveats that do not change the design.

### Resolved into the design

1. **Account assignment is dynamic (per-GET).** The bridge picks a free account
   *at GET time*, so 2 concurrent streams are guaranteed whenever the two
   requested items are each available on a free account. The catalog records
   **every account that carries an item** (`MovieEntry.sources` /
   `EpisodeEntry.sources`); cross-account dedup keeps one entry but *unions* its
   sources. `account_strategy` (`round_robin` / `prefer_account_*`) becomes only
   the *order* in which free candidate accounts are tried.

2. **One playback is many HTTP requests — the slot gates *content*, not
   connections.** The single most important correctness point. Under `rclone
   mount --vfs-cache-mode full`, one Plex playback opens **several concurrent
   Range requests** for one file: Plex probes the file header *and* the tail
   (moov atom / index) before playing, and rclone's VFS spawns separate
   downloaders for non-contiguous ranges. A naïve "one GET holds the account's
   `Semaphore(1)`" design would `503` the second request of the *same* playback
   and break it. The bridge therefore accounts by **(account, file)**:
   concurrent requests for a file already streaming on account A all reuse A
   (one upstream stream); only a request for a *genuinely different* file
   consumes a fresh slot. See the concurrency model in `plan.md`.

3. **Advertised file size must be correct *before* Plex's first scan.** Plex
   issues a Range request near EOF based on the size returned by `PROPFIND`. If
   that size is a 4 GiB placeholder and the real file is smaller, the upstream
   returns `416 Range Not Satisfiable`, which we mirror, and the scan fails.
   Lazy resolution cannot fix this — the wrong size is already cached by
   rclone's `--dir-cache-time`. Decision: **resolve sizes at build time via
   `HEAD`, incrementally** — only items absent from `size_cache.json` are
   probed, so the first build is slow but every later build is fast. The 4 GiB
   placeholder survives only as a last-resort value for items whose `HEAD`
   failed (logged, retried next build).

4. **API calls consume the stream slot.** Build is therefore serial per account
   and shares the slot with playback. One per-account slot manager guards *all*
   upstream use — catalog API fetches, build-time size `HEAD`s, request `HEAD`s,
   playback. Build acquires the slot per call (waiting, with a timeout) so a
   playback can interleave between calls; the two accounts still build in
   parallel with each other.

5. **Series refresh is incremental.** `get_series_info` is one slot-blocking
   call per series; several hundred series on a slow provider would make a naïve
   full rebuild take 1–3 h and degrade playback throughout. The builder carries
   forward the previous catalog's episode data and only calls `get_series_info`
   for series whose `series_id` is new (or whose `last_modified` / episode count
   changed). Steady-state nightly rebuilds then cost minutes.

6. **`/healthz` must not require auth.** The brief lists `/healthz` under
   "Admin (all behind basic auth)" but also specifies an *unauthenticated*
   Docker healthcheck (`urllib.request.urlopen`). `urlopen` raises `HTTPError`
   on the resulting `401`, so the healthcheck would always fail, the container
   would never become healthy, and `depends_on: service_healthy` would never let
   rclone start. Decision: `/healthz` is **unauthenticated** (it exposes only
   catalog counts and `built_at`, and the container is not exposed externally);
   `/metrics` and `/admin/*` stay behind basic auth. A deliberate, documented
   deviation from the brief.

### Minor caveats (no design change)

7. **No TMDb-ID fallback.** Out of scope per the brief. If the provider returns
   mostly empty `tmdb` fields, Plex match accuracy drops. The `tmdb_id`
   extraction path is kept isolated so an enrichment step can slot in later
   without touching naming/serving.

8. **PROPFIND on a missing path** returns the brief's "207 multistatus with an
   inner `<D:status>...404...</D:status>`" rather than a bare `404` — a
   deliberate, slightly non-standard choice.

9. **`uv.lock` generation needs network.** Producing a committed lockfile
   requires package-index access — see open question Q1.

10. **Content freshness lags up to `--dir-cache-time` (24 h).** With
    `--poll-interval 0`, rclone will not see catalog changes — including those
    from `POST /admin/refresh` — until its directory cache expires. Expected;
    documented in the README.

## Open questions

| # | Question | Why it matters | Assumed default if unanswered |
|---|----------|----------------|-------------------------------|
| Q1 | Is the package index reachable for `uv.lock`? | Step 1 deliverable | Generate lock if reachable; else commit `pyproject.toml` only and document |
| Q2 | Does the provider tolerate 2+ concurrent connections to one stream URL from one account? | If it counts raw connections, even a single rclone playback (header+tail probe) could fail upstream — rclone tuning would be required | Assume same-file concurrent connections are allowed; the bridge collapses them onto one account. Flag for real-world testing + README rclone-tuning notes |
| Q3 | Is a slow first build (build-time `HEAD` per item) acceptable? | First build of a large library may take 30 min – several hours | Proceed with incremental build-time size resolution; document expected first-build duration |
| Q4 | Multiple source entries in one library pointing at the *same* account — merge or keep separate? | Affects dedup input | Merge: matched categories for an account are unioned |
| Q5 | When a library is `enabled: false`, persist a stale on-disk node for it? | Persistence shape | Drop disabled libraries from the persisted catalog |

## Explicitly out of scope (v1)

- TMDb API enrichment / fallback for missing IDs.
- Write operations (the filesystem is read-only; write verbs → 403).
- Live TV / EPG (VOD only).
- HTTPS termination (run behind a reverse proxy if ever needed; brief says do
  not expose externally).

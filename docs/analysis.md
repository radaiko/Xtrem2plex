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
- Size strategy avoids HEAD-storming a 1-slot account at build time.

## Design concerns / gaps to flag

These do not block implementation — the brief is explicit enough to build as
written — but they are worth surfacing before/while building.

1. **Account assignment is dynamic (resolved — see Resolved decisions).** The
   bridge picks a free account *at GET time*, so 2 concurrent streams are
   guaranteed whenever the two requested items are each available on a free
   account. This requires the catalog to record **every account that carries an
   item**, not a single pre-assigned one. Dedup across accounts therefore keeps
   one entry but *unions* its account sources (see data model in `plan.md`).
   The brief's `account_strategy` (`round_robin` / `prefer_account_*`) is
   retained only as the *ordering* in which candidate accounts are tried when
   more than one slot is free.

2. **Per-account slot enforcement is required, not optional.** Because API
   calls also consume the slot (resolved Q1), a single per-account
   `asyncio.Semaphore(1)` must guard *all* upstream use of that account —
   catalog API fetches, `HEAD` size probes, and playback streams alike. When no
   candidate account has a free slot, the proxy returns `503` with a
   `Retry-After` header; rclone/Plex retry at a higher level.

3. **Catalog build is serial per account.** Since API calls hold the slot,
   build cannot fan out concurrently on a single account — `get_vod_streams`,
   `get_series_info`, etc. run one at a time per account (the two accounts still
   proceed in parallel with each other). The slot semaphore is acquired
   per-call, not for the whole build, so a playback request can interleave
   *between* API calls rather than waiting out an entire refresh. Series
   libraries with many `get_series_info` calls will have long refresh times on a
   slow provider — fine for a nightly cron, but the README should set
   expectations and the default cron (04:00) keeps it off peak hours.

4. **4 GiB placeholder size.** The brief itself calls this the most
   likely-to-need-tuning value. Plex may mis-handle a wrong size during initial
   scan. Architecture stays compatible with a HEAD-per-item build-time pass; no
   action now beyond keeping `catalog.py` / size-cache logic cleanly separable.

5. **No TMDb-ID fallback.** Explicitly out of scope per the brief. If the
   provider returns mostly empty `tmdb` fields, Plex match accuracy drops and a
   follow-up addendum spec is needed. Build the `tmdb_id` extraction path so an
   external enrichment step can slot in later without touching naming/serving.

6. **PROPFIND on a missing path.** The brief asks for "207 with 404 inside" for
   a non-existent path. Plain WebDAV would return a bare `404`. We follow the
   brief (multistatus envelope with an inner `<D:status>...404...</D:status>`),
   but flag it as a deliberate, slightly non-standard choice.

7. **`uv.lock` generation needs network.** Producing a committed lockfile
   requires access to the Python package index. This depends on the remote
   environment's network policy. If the index is unreachable, step 1 cannot
   produce a real `uv.lock` — see open question Q3.

## Resolved decisions

- **Account assignment: dynamic per-GET.** The bridge selects a free account's
  slot at playback time. Catalog entries carry *all* accounts that have the
  item; the proxy chooses among the free ones.
- **`player_api.php` calls consume the stream slot.** Catalog build fetches
  serially per account and shares one per-account `Semaphore(1)` with the proxy
  and `HEAD` probes. The two accounts still build in parallel with each other.

## Open questions

| # | Question | Why it matters | Assumed default if unanswered |
|---|----------|----------------|-------------------------------|
| Q3 | Is the package index reachable in this environment for `uv.lock`? | Step 1 deliverable | Generate lock if reachable; otherwise commit `pyproject.toml` only and document |
| Q4 | Multiple source entries in one library pointing at the *same* account — merge or keep separate? | Affects dedup input and category resolution | Merge: all matched categories for an account are unioned |
| Q5 | When a library is `enabled: false`, should a stale on-disk catalog node for it still be persisted? | Persistence shape | Drop disabled libraries from the persisted catalog |

## Explicitly out of scope (v1)

- TMDb API enrichment / fallback for missing IDs.
- Dynamic account load-balancing and slot accounting.
- Write operations (the filesystem is read-only; write verbs → 403).
- Live TV / EPG (VOD only).
- HTTPS termination (run behind a reverse proxy if ever needed; brief says do
  not expose externally).

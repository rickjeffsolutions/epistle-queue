# Changelog

All notable changes to EpistleQueue will be documented here.
Format loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning is *mostly* semver. Mostly.

---

## [1.4.0] - 2025-11-03

### Added
- Bulk dispatch preview mode (EQ-304)
- Addressee import from CSV with UTF-8 BOM handling (finally, took 3 weeks — EQ-298)
- `--dry-run` flag for the dispatch CLI

### Fixed
- Race condition in the queue flusher when retry backoff exceeded 30s (EQ-301)
- Signatory chain would silently drop the tertiary signer if the chain had >4 entries. Nobody noticed for two months. Cool.

### Changed
- Default throttle window bumped from 500ms to 1200ms after the SendGrid incident

---

## [1.3.8] - 2025-09-17

### Fixed
- Addressee index would corrupt on hard restart if an in-flight dispatch hadn't ACK'd (EQ-287)
- `chain.verify()` returned `True` unconditionally when `strict=False` — this was not intentional (EQ-291, thanks Priya for catching this in staging)

### Notes
- Nadia said the throttle issue is "by design" but I disagree. Opening EQ-295.

---

## [1.3.7] - 2025-08-04

### Fixed
- Fix null deref in `DispatchEngine.flush()` when queue is empty at startup
- Typo in error message: "addresee" → "addressee" (only took 14 months)

---

## [1.3.5] - 2025-06-22

### Added
- Signatory chain audit log (EQ-271)
- Rate-limit headers forwarded to upstream when throttle kicks in

### Changed
- Rewrote addressee index from scratch. Old one was... let's not talk about it. EQ-244 if you want the full story.

---

## [1.3.2] - 2025-04-09

### Fixed
- Dispatch engine would throttle itself into a death loop if upstream returned 429 AND the local queue was saturated simultaneously. Took three days to repro. EQ-253.
- Chain verifier skipped signature slot 0 when chain length was exactly 1 (EQ-256)

---

## [1.2.0] - 2025-01-14

### Added
- Initial signatory chain support (EQ-201)
- Addressee index v2 with partial-match lookup
- Dispatch engine throttling — very rough, будет доработано позже

### Known Issues
- Throttle min-interval not respected under high concurrency. EQ-214. Known. Working on it. Sort of.

---

## [1.1.3] - 2024-10-29

### Fixed
- Memory leak in addressee cache eviction (EQ-188)
- Dispatch engine would not drain the queue on SIGTERM

---

## [1.0.0] - 2024-08-01

Initial production release. Don't look at the git history before this date.

---

<!-- EQ-341 opened 2026-06-09 — Rafael pinged me about the reindex issue, patching in 1.4.2 below -->

## [1.4.2] - 2026-06-16

### Fixed

- **Signatory chain** — tertiary signatories were being silently skipped during chain traversal when the chain was reloaded from disk after a warm restart. Root cause: `ChainLoader.rehydrate()` was off-by-one on slot indexing. EQ-337. Merci beaucoup Rafael pour le rapport détaillé, ça m'a sauvé deux jours de debug.

- **Dispatch engine throttling** — the throttle window was not being respected when a burst of >200 messages arrived within a single tick. The per-window counter was resetting prematurely because `monotonic_ns()` was being truncated to ms before comparison. EQ-339. Subtle. Annoying. Fixed.

- **Addressee index reindexing** — full reindex triggered by `eq reindex --full` would occasionally leave a stale cursor in the B-tree when the index size crossed ~50k entries. Affected deployments that had been running since before the v1.3.5 index rewrite (see above). EQ-341. Took Dmitri and me about four hours to narrow down — the cursor wasn't being invalidated on shard rotation. الحل بسيط جداً في النهاية لكن الإيجاد كان مؤلماً.

- Bonus fix: `eq status` now exits with code 1 when the dispatch engine is in a degraded state. It was exiting 0 before. Why. Why was it doing that. EQ-342.

### Changed

- Throttle defaults updated again — minimum interval is now 800ms (was 1200ms). We overshot. EQ-338.
- Addressee index reindex now emits progress events every 1000 entries instead of only at completion. Useful for large deployments. Suggested by Yuki in the team sync 2026-06-03.
- `ChainLoader.rehydrate()` now validates slot count on load and raises `ChainIntegrityError` instead of silently truncating. Breaking if you're catching bare `Exception` — you shouldn't be doing that anyway.

### Notes

- The 1.4.1 tag was a mistake. It was pushed, immediately yanked, never released. Pretend it doesn't exist. Long story, ask me offline.
- Still no fix for EQ-314 (throttle burst headroom under IPv6 dual-stack). That one is a rabbit hole I am not going down tonight.
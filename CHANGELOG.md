<!-- last touched: 2026-07-02, mira asked me to clean this up before the sprint retro, doing it now at like 2am because of course -->
<!-- EQ-1184 still open, don't reference it here yet -->

# Changelog

All notable changes to EpistleQueue are documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Semver-ish. Don't @ me.

---

## [1.9.4] — 2026-07-02

*Iterum ad laborem.* Another maintenance drop. Mostly boring stuff but the
signatory chain fix is actually important — see EQ-1201 for the full mess.

### Fixed

- **Signatory chain validation** — chains with more than 3 co-signatories were
  silently dropping the terminal signer if their cert had a trailing newline in
  the PEM block. Found this because Halvard's batch jobs kept rejecting valid
  notarial packets. Ridiculous. Fixed in `validator/chain.go` around line 312.
  <!-- TODO: write a regression test, I keep saying I will -->
- **Dispatch queue throughput regression** introduced in 1.9.2 — the goroutine
  pool was being re-initialized on every flush cycle instead of once at startup.
  Queue throughput dropped ~34% under load. *Culpa mea.* That was my fault,
  I refactored the init path in a hurry and didn't benchmark it. Fixed. Numbers
  are back to baseline (roughly 4,200 epistles/sec on the reference box).
- Archive indexing would emit duplicate `seq_id` entries when the underlying
  store returned a partial page on cursor advancement. Only manifested when
  archive size exceeded ~800k records. EQ-1198. *Quis custodiet ipsos custodes*
  — nobody was watching the index writer, apparently.
- Fixed a nil-pointer panic in `dispatch/router.go` if `RecipientManifest` was
  initialized but `Routes` was left as nil slice instead of empty. Ticket EQ-1207.
  Нашёл это случайно, было неприятно.

### Changed

- Dispatch queue worker count now defaults to `2 * runtime.NumCPU()` instead of
  the hardcoded `8` from basically forever ago. Should help on the smaller nodes.
  Configurable via `EPISTLE_WORKER_POOL` env if you hate this.
- Archive index rebuild (`epistle-queue reindex`) now reports progress every
  10,000 records instead of every 50,000. Mira said the old interval felt "dead"
  during large rebuilds. Fine.
- `SignatoryChain.Verify()` now returns a typed `ErrChainIncomplete` instead of
  a generic `errors.New(...)` so callers can distinguish it. *Distingue tempora.*
  Downstream consumers should update their error handling — old string matching
  will still work for now but I'm deprecating it probably in 1.10.x.

### Performance

- Archive cursor advancement: ~18% faster on cold reads after removing a
  redundant stat call that was checking file mtime on every page. EQ-1193.
  <!-- blocked since March 14 on getting Dmitri to review the buffer pool changes,
       those are NOT in this release, still waiting -->
- Signatory cache TTL is now lazily evaluated instead of computed at insert time.
  Small but measurable under high-rotation key scenarios.

### Notes

*Festina lente.* We rushed 1.9.2 and paid for it. This patch should stabilize
things before the 1.10 work begins. Please do not deploy to prod on a Friday.
I'm serious this time.

Known issue: `reindex` with `--parallel` flag still occasionally deadlocks on
archives that have gaps in their sequence range. EQ-1211 is open. Workaround:
don't use `--parallel` for now. *Patience, patience.*

---

## [1.9.3] — 2026-05-18

### Fixed

- Hot-reload of TLS certs was not picking up intermediate CA changes, only
  leaf cert changes. EQ-1177.
- `epistle-queue drain` would exit 0 even when queue flush timed out. Now
  exits 1 and prints remaining depth. Should've been this way from the start.
- Corrected off-by-one in archive segment boundary detection. Affected archives
  created on DST transition days (yes really, EQ-1181).

### Changed

- Minimum Go version bumped to 1.23. We were already using slices package
  stuff that technically required it, just wasn't enforced.

---

## [1.9.2] — 2026-04-03

### Added

- Configurable dispatch flush interval (`EPISTLE_FLUSH_MS`, default 50ms).
- `SignatoryChain` now supports optional timestamping authority (TSA) fields.
  *Tempus fugit* and all that — audit folks wanted timestamps.

### Fixed

- Memory leak in long-running `archive watch` processes. EQ-1159.
- Router would panic on empty `RecipientManifest.Routes` (partial fix —
  full fix landed in 1.9.4, see above).

### Known Issues (at time of release)

- Goroutine pool re-init regression introduced here. See 1.9.4 for fix.
  *Errare humanum est.* I was tired.

---

## [1.9.1] — 2026-02-11

### Fixed

- Archive index corruption when writer process was killed mid-flush. Added
  WAL-style recovery. EQ-1144.
- `validate` subcommand was ignoring `--strict` flag entirely (LOL). EQ-1148.

---

## [1.9.0] — 2026-01-20

### Added

- Archive indexing subsystem (experimental in 1.8.x, now stable).
- Multi-signer `SignatoryChain` support. *Per aspera ad astra.*
- Dispatch queue metrics endpoint at `/_eq/metrics` (Prometheus format).
- `epistle-queue reindex` CLI command.

### Changed

- Config file format changed from TOML to YAML. Migration tool:
  `epistle-queue migrate-config`. TOML still accepted but deprecated.

### Removed

- Legacy `--legacy-router` flag removed. Should've been gone in 1.8.
  If you're still using it: *mea maxima culpa*, also please update.

---

## [1.8.x] and earlier

See `docs/archive/CHANGELOG-pre-1.9.md` for older history.
I stopped keeping good notes before 2025, sorry.
<!-- EQ-841 was a nightmare and I don't want it in here -->
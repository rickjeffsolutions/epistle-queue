# CHANGELOG

All notable changes to EpistleQueue will be noted here. I try to keep this up to date.

---

## [2.4.1] - 2026-04-02

- Fixed a regression introduced in 2.4.0 where countersignature validation was skipping the second signatory in certain apostolic exhortation workflows (#1337). This was a bad one, sorry.
- Tightened up read-receipt confirmation logic so dispatch timestamps actually reflect when the communiqué left the queue rather than when it was enqueued. Closes #1421.
- Minor fixes.

---

## [2.4.0] - 2026-03-14

- Overhauled the protocol hierarchy engine to properly enforce inter-dicastery precedence rules — permanent secretaries no longer appear below auxiliary countersignatories in the approval chain (#892). Took longer than expected but it's solid now.
- Added subject-matter faceting to the archive index; you can now filter by pastoral vs. doctrinal vs. administrative correspondence without it falling back to a full scan every time.
- Introduced draft versioning with a proper diff view so you can actually see what changed between the second and third revision of a pastoral letter without just trusting your memory.
- Performance improvements.

---

## [2.3.2] - 2025-11-29

- Addressee lookup was choking on hyphenated dicastery names in certain edge cases. Patched the tokenizer. (#441)
- Ministerial decree templates now carry their required countersignatory roles through the copy-forward flow instead of silently dropping them. This was causing dispatches to go out under-signed, which is not great.

---

## [2.2.0] - 2025-08-07

- First pass at the bulk-dispatch interface for encyclical distribution lists. Still a few rough edges with very large addressee sets but it works for the common case.
- Reworked how the archive handles superseded correspondence — prior versions of a letter are now properly linked under a canonical thread ID rather than floating loose in the index.
- Signatory role definitions are now configurable per institution rather than hardcoded. Should have done this a long time ago.
- Minor fixes.
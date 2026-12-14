# payments-release-audit-380

Release: 3.8.0
Policy version: 7
Blocking commits: 25

## Go/no-go pack — release 3.8.0

- `release_audit.docx` — the release readiness memo (go/no-go review for the 3.8.0 cut), filled from the audit template per release policy v7.
- `release_ledger.xlsx` — worksheet `Blocking`: all 25 release-blocking commits with `sha`, `short_sha`, `author`, `date`, `subject`, `category`, `service`, `risk`.

## Summary

- Blocking commits: 25 (13 features, 7 fixes, 5 message-flagged)
- Critical-risk blocking commits: 9
- Earliest blocking commit: 15354be (2026-08-02)
- Latest blocking commit: 3a19cc0 (2026-10-13)

Audit window: 2026-08-01 through 2026-10-20 (UTC, inclusive), per release policy v7. Commits failing any blocking condition (outside the window, non-shipping type, revert, or no declared break) are excluded; risk is derived from the authoritative service registry tier (1 → critical, 2 → high, 3 → medium).

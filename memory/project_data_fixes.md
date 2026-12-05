---
name: one-off-data-fixes-via-ensureschema
description: How to fix live DB data when RDS is unreachable from Jason's machine — guarded one-time UPDATE in ensureSchema()
metadata:
  type: project
---

RDS is NOT reachable from Jason's machine (security group allowlists a stale IP;
changing the SG was denied by the permission classifier — do not retry). Admin
API needs a login Claude doesn't have. So the working pattern for live data
fixes is a **guarded one-time UPDATE in `ensureSchema()` in server/seed.ts**,
shipped via normal push-to-main deploy (~5 min).

**Why:** ensureSchema runs on every boot; the WHERE clause must match ONLY the
wrong value so it no-ops after first run and can never clobber later staff edits.

**How to apply:** `UPDATE <table> SET col = <new> WHERE <key> = <row> AND col = <old wrong value>`.
Verify afterward against the live public API (curl) or the page itself.

**Example (applied 2026-11):** Gingerbread Bash sign-up date Sun Dec 6 → Sat
Dec 5 (commit 0d1bdcc). The guard was removed again in b600cf8 after it applied —
that add-then-delete pair is the full lifecycle of the pattern.

Related: [[AWS infrastructure references]] has the RDS endpoint; see also
feedback_seed_data.md (never auto-recreate admin content in seed.ts — guarded
one-time fixes are the allowed exception precisely because they self-neutralize).

Also learned: sign-up event dates shown on public pages (e.g. "Sunday, December 6")
come from `signup_events.event_date`/`event_end_date` (stored UTC, plain
timestamp), never from code — and a QR code / URL keyed on the slug survives
data edits.

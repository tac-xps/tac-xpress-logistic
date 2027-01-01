# Business Continuity & Disaster Recovery

TAC-XPRESS separates runtime operations, encrypted offsite backup capture, independent backup verification, and offline database restoration into distinct responsibilities and repositories.

## 1. Regional Database & Staging Separation

- **Production Primary:** Hosted Supabase PostgreSQL (`ap-south-1`, Mumbai) co-located with Vercel (`bom1`, Mumbai).
- **Pre-Production Staging:** Isolated Mumbai staging Supabase project for schema and workflow validation prior to production release.
- **Cold Rollback Safety Net:** Previous-region snapshot kept paused as an untouched 14-day cold rollback archive during post-migration stabilization.

## 2. Background Processing & Operational Recovery

- External provider calls (LeminAI/WPBox WhatsApp, Resend transactional email, OpenRouter support triage) execute behind leased `background_jobs` rows and signed webhook boundaries.
- Scheduled cron handlers (`/api/cron/communications`, `/api/cron/sla-check`, `/api/cron/cleanup`) execute retries, SLA checks, and hygiene sweeps. Administrators inspect and replay failed jobs through the dead-letter queue (`dead_letter_queue`) console.

## 3. Encrypted Offsite Backup Capture ([`tac-xpress-ops`](https://github.com/tac-xps/tac-xpress-ops))

- **Encrypted Vault:** Captures compressed PostgreSQL dumps into an encrypted Restic repository stored on Cloudflare R2 (`tac-xpress-vault`).
- **Concurrency Safety:** Uses conditional S3 lease checks and `--env-only --no-prune` discipline to prevent overlapping capture runs from corrupting vault state.
- **Cryptographic Attestation:** Signs completion metadata with Ed25519 keys and records ciphertext inventory checks.
- **Dedicated Test Coverage:** Validated by `6` Vitest suites covering backup freshness, durable checkpoints, workflow validation, and ciphertext inventory.

## 4. Independent Read-Only Verification ([`tac-xpress-monitor`](https://github.com/tac-xps/tac-xpress-monitor))

- **Minimal Footprint:** Declares `zod` as its sole runtime dependency, with zero database drivers, zero Supabase credentials, and zero Restic vault decryption keys.
- **Attestation & Freshness Checks:** Independently verifies Ed25519 signatures, R2 object existence via read-only AWS SigV4 token, backup freshness windows, and dead-man's switch heartbeat pings (`4` Vitest suites).

## 5. Capture vs. Verification vs. Actual Restoration

1. **Backup capture** proves encrypted snapshots were written to offsite storage.
2. **Independent verification** proves signed attestations and fresh encrypted objects exist without exposing decryption secrets to the monitor.
3. **Database restoration** requires periodic offline restore rehearsals (`rehearse:restore` against disposable PostgreSQL 17 instances) to validate schema, RLS policies, and row-level integrity end to end.

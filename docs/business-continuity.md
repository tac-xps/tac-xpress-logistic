# Business Continuity & Disaster Recovery

TAC-XPRESS separates runtime operations, encrypted offsite backup capture, independent backup verification, and offline database restoration into distinct responsibilities.

## 1. Background Processing & Operational Recovery

- External provider calls (WhatsApp, transactional email, payment callbacks) run behind server-side job and webhook boundaries.
- Scheduled cron handlers execute communication retries, SLA checks, and cleanup tasks, while administrators can inspect and replay failed jobs through the dead-letter queue (DLQ) console.

## 2. Encrypted Offsite Backup Capture (`tac-xpress-ops`)

The `tac-xpress-ops` repository automates encrypted database backup capture outside the primary web application runtime:

- **Encrypted Vault:** Captures compressed PostgreSQL dumps into an encrypted Restic repository stored on S3-compatible object storage.
- **Concurrency Safety:** Uses conditional S3 lease checks and active Restic lock inspection to prevent overlapping capture runs from corrupting vault state.
- **Cryptographic Attestation:** Signs completion metadata with Ed25519 keys (`scripts/vault-attestation.ts`) and records ciphertext inventory checks.
- **Dedicated Test Coverage:** Validated by `6` Vitest suites covering backup freshness, durable checkpoints, workflow validation, and ciphertext inventory.

## 3. Independent Read-Only Verification (`tac-xpress-monitor`)

The `tac-xpress-monitor` repository verifies backup health across an isolated credential boundary:

- **Minimal Footprint:** Declares `zod` as its sole runtime dependency, with zero database drivers, zero Supabase credentials, and zero Restic vault decryption keys.
- **Attestation & Freshness Checks:** Independently verifies Ed25519 signatures, snapshot existence, ciphertext inventory, and backup freshness windows (`4` Vitest suites).

## 4. Capture vs. Verification vs. Actual Restoration

TAC-XPRESS explicitly distinguishes three separate continuity controls:

1. **Backup capture** proves encrypted snapshots were written to offsite storage.
2. **Independent verification** proves signed attestations and fresh encrypted objects exist without exposing decryption secrets to the monitor.
3. **Database restoration** requires periodic offline restore rehearsals (`rehearse:restore` against disposable PostgreSQL 17 instances) to validate schema, RLS policies, and row-level integrity end to end.

Independent monitoring complements—but never replaces—periodic restore rehearsals.

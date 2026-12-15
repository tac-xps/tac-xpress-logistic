# System Architecture

**Author & Copyright Holder:** Oliver Oinam

TAC-XPRESS is architected as a modular commercial freight platform with clear boundaries between public presentation, private runtime business logic, isolated backup capture, and independent backup monitoring.

## 1. Multi-Repository Isolation Model

Rather than mixing operational secrets or exposing business rules in one public codebase, the platform operates across strict repository tiers:

```mermaid
flowchart TB
  Showcase["tac-xpress-logistic (Public Showcase)\nDocumentation, Architecture Diagrams, Visual Brand Assets"]

  subgraph CoreOrg["Private Operational Repositories (tac-xps)"]
    App["tac-xpress (Private)\nNext.js 16 Full-Stack Platform\nPublic Site, Tracking, Checkout, Dashboard & Driver App"]
    Ops["tac-xpress-ops (Private)\nEncrypted Restic Backup Capture & Schema Baseline"]
    Mon["tac-xpress-monitor (Private)\nRead-Only Ed25519 Signature & Freshness Monitor"]
  end

  subgraph Services["Managed Cloud Infrastructure"]
    DB["PostgreSQL + Private Object Storage"]
    Payments["Razorpay Payment Gateway"]
    Comms["WhatsApp Relay & Transactional Email"]
    Security["Arcjet Edge Protection & Sentry Telemetry"]
    R2["Cloudflare R2 Encrypted Backup Vault"]
  end

  App --> DB
  App --> Payments
  App --> Comms
  App --> Security
  Ops --> DB
  Ops --> R2
  Mon --> R2
```

### Why Separate Repositories Exist
- **Intellectual Property Protection:** Proprietary freight weight algorithms, GST invoicing workflows, role-based guards, and UI source files stay private inside `tac-xpress`.
- **Credential Compartmentalization:** `tac-xpress-ops` has backup vault credentials without application signing keys; `tac-xpress-monitor` verifies signed backup attestations with read-only metadata access only.
- **Public Transparency Without Code Leakage:** `tac-xpress-logistic` provides partners, auditors, and clients with full architectural visibility while guaranteeing that cloning this public repo provides zero runnable source code or secrets.

## 2. Server-Side Execution & Bundle Safety

Every sensitive domain boundary executes exclusively on the server:
- **Public Client Surface:** Receives rendered UI markup, optimized media, and interactive UI state only. Zero database connections, GST computation rules, or payment secrets enter client JavaScript bundles.
- **Authenticated Workspace:** Every page, Server Action, and API route re-verifies session identity and active staff status against PostgreSQL before reading or mutating shipments, manifests, or invoices.
- **Signed Public Transactions:** Invoice settlement links, tracking projections, and customer receipt downloads enforce server-side cryptographic checks and strict field redaction so personally identifiable staff/internal records never leak on public pages.

## 3. Hosting Portability (Serverless & Dedicated VPS)

Although currently deployed with automated CI/CD on Vercel (`https://tacservice.in`), core infrastructure avoids platform lock-in:
- **Database & Storage:** Standard PostgreSQL driver pooling paired with S3-compatible object storage and private bucket signing.
- **Document Rendering:** Uses a browser executable path abstraction supporting serverless Chromium today or native system Chromium inside a Docker container on a Linux VPS.
- **Scheduled Workers:** Cron endpoints trigger communication retries, SLA monitoring, and cleanup via authenticated HTTP bearer calls, transferable directly to Linux `crontab` or systemd timers when running self-hosted.

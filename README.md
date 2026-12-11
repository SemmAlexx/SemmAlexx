# SemmAlexx

Web applications · Next.js & TypeScript · C#/.NET & Angular · Python automation · Flutter

Selected public work with source code, real screenshots and local run instructions.
The repositories describe what is implemented, what was checked and the scope of
each release.

**[Published product walkthroughs and releases →](https://semmalexx.github.io/SemmAlexx/)**

**Try a live product: [ScopeMint estimate studio](https://semmalexx.github.io/scopemint/).**
Create an estimate, download its PDF and reopen it offline after the initial load.

For C#/.NET and Angular, see the [support workspace](https://github.com/SemmAlexx/caselane).
For a focused first look, start with [CSV import and reconciliation](https://github.com/SemmAlexx/rowport),
[appointment booking](https://github.com/SemmAlexx/slotharbor),
[document review](https://github.com/SemmAlexx/invoicedock), or
[workflow delivery](https://github.com/SemmAlexx/opsrelay). Each includes reproducible
checks, actual evidence and a clear implementation boundary.

## ScopeMint — Live Estimate Studio

A released, original Next.js and TypeScript tool for creating estimates and
downloading real PDF documents. Includes exact minor-unit calculations, IndexedDB
storage, read-only final versions, revisions, archive/restore and validated JSON
backups. Its PWA cache supports reopening estimates and generating PDFs offline.

Verified with 19 domain/PDF checks and 21 Chromium scenarios before deployment.
The public site was then checked in a fresh browser: PDF download, backup restore,
offline reload and PDF generation, plus a mobile layout without horizontal overflow.

Version 1.0 completes the documented single-browser workflow. Data stays in that
browser profile; users keep backups and share PDFs themselves. This self-initiated
product uses synthetic public examples. No cloud sync, payments, paid customer
deployment or customer usage is claimed.

[Open the live app](https://semmalexx.github.io/scopemint/) · [Release 1.0](https://github.com/SemmAlexx/scopemint/releases/tag/v1.0.0) · [Watch the workflow](https://github.com/SemmAlexx/scopemint/blob/a6eeee8dcf32f3e2c2d24c0145b29c84ef60d035/docs/walkthrough.webm) · [Source and acceptance evidence →](https://github.com/SemmAlexx/scopemint)

<a href="https://semmalexx.github.io/scopemint/"><img src="https://raw.githubusercontent.com/SemmAlexx/scopemint/a6eeee8dcf32f3e2c2d24c0145b29c84ef60d035/docs/preview.png" alt="Actual ScopeMint public estimate studio showing synthetic line items, discount, tax and the exact total" width="800"></a>

## CaseLane — .NET & Angular Support Workspace

**Local release 1.0:** [Watch the workflow](https://semmalexx.github.io/caselane/) · [Download and run](https://github.com/SemmAlexx/caselane/releases/tag/v1.0.0) · [User guide](https://github.com/SemmAlexx/caselane/blob/94b3a41291eba9d8134b82b7bc5be31d8bcb440b/docs/USER_GUIDE.md)

An original C# / ASP.NET Core and Angular application with actual PostgreSQL,
Entity Framework Core and authenticated SignalR WebSockets. Includes customer and
agent views, two synthetic company workspaces, private team notes, ownership,
elapsed-UTC first-response targets and role-filtered history exports.

Verified with 23 C#/PostgreSQL checks and 21 Chromium/HTTP scenarios. Independent
writers contend for the same version; one commits and one is refused. Separate
browsers verify live public replies, private-note exclusion, and notification
isolation from other customers, companies and revoked sessions.

Includes an actual walkthrough, generated OpenAPI route/request contract and
handover guide. Local reference with synthetic users and cases; no external email,
production hosting, SQL Server/Azure integration or customer deployment is claimed.

[Watch the actual support walkthrough](https://github.com/SemmAlexx/caselane/blob/94b3a41291eba9d8134b82b7bc5be31d8bcb440b/docs/demo.webm) · [Explore the C# / Angular source and acceptance evidence →](https://github.com/SemmAlexx/caselane)

<a href="https://github.com/SemmAlexx/caselane"><img src="https://raw.githubusercontent.com/SemmAlexx/caselane/94b3a41291eba9d8134b82b7bc5be31d8bcb440b/docs/preview.png" alt="Actual CaseLane C# and Angular support desk showing a synthetic conversation, private internal note, first-response target and agent ownership" width="800"></a>

## RowPort — CSV Import & Reconciliation

**Local release 1.0:** [Watch the workflow](https://semmalexx.github.io/rowport/) · [Download and run](https://github.com/SemmAlexx/rowport/releases/tag/v1.0.0) · [User guide](https://github.com/SemmAlexx/rowport/blob/d61c988727a8bfd47246f2a61044ae0c2fa93a10/docs/USER_GUIDE.md)

An original Node.js and React reference that imports CSV into actual PostgreSQL.
Includes explicit column mapping, source fingerprints, dry-run decisions,
quarantine reasons, atomic application, reconciliation receipts and evidence
exports. Repeated application reuses the completed batch.

Verified with 22 Node/domain/PostgreSQL checks and 16 Chromium/HTTP workflows.
Concurrent clients apply a plan once; stale target snapshots are refused. Rollback
checks every affected contact before writing, preserving later edits and retaining
source and change history.

Includes an actual recorded walkthrough and handover guide. This is a bounded,
local single-operator reference with synthetic contacts; no external CRM connector,
production deployment or customer migration is claimed.

[Watch the real import walkthrough](https://github.com/SemmAlexx/rowport/blob/d61c988727a8bfd47246f2a61044ae0c2fa93a10/docs/demo.webm) · [Explore the source and PostgreSQL acceptance evidence →](https://github.com/SemmAlexx/rowport)

<a href="https://github.com/SemmAlexx/rowport"><img src="https://raw.githubusercontent.com/SemmAlexx/rowport/d61c988727a8bfd47246f2a61044ae0c2fa93a10/docs/preview.png" alt="Actual RowPort local PostgreSQL reference showing explicit CSV mapping, create/update/unchanged/quarantine counts and synthetic source-row decisions" width="800"></a>

## SlotHarbor — Appointment Booking

**Local release 1.0:** [Watch the workflow](https://semmalexx.github.io/slotharbor/) · [Download and run](https://github.com/SemmAlexx/slotharbor/releases/tag/v1.0.0) · [User guide](https://github.com/SemmAlexx/slotharbor/blob/1f2ac9732118944e926709638dba4c34bcc53a5c/docs/USER_GUIDE.md)

An original Node.js and React booking reference with server-generated availability,
IANA time-zone conversion, atomic overlap protection and private reschedule/cancel
links. Includes a protected studio desk, real local SMTP capture, a durable
notification outbox and downloadable calendar snapshots.

Verified with 18 native/domain checks and 17 Chromium/HTTP workflows. Two
independent SQLite connections and 18 concurrent HTTP requests contend for a slot;
only one reservation succeeds. Actual SMTP failure/recovery is also tested.

Includes a real recorded walkthrough, explicit acceptance criteria and a handover
guide. The studio, guests and captured emails are synthetic/local; no payment,
external calendar sync, external email delivery or production deployment is claimed.

[Watch the real booking walkthrough](https://github.com/SemmAlexx/slotharbor/blob/1f2ac9732118944e926709638dba4c34bcc53a5c/docs/walkthrough.webm) · [Explore the source and acceptance evidence →](https://github.com/SemmAlexx/slotharbor)

<a href="https://github.com/SemmAlexx/slotharbor"><img src="https://raw.githubusercontent.com/SemmAlexx/slotharbor/1f2ac9732118944e926709638dba4c34bcc53a5c/docs/images/booking.png" alt="Actual SlotHarbor appointment page with session selection, time-zone control and server-generated available slots in a synthetic reference studio" width="800"></a>

## InvoiceDock — OCR Invoice Review

**Local release 1.1:** [Watch the workflow](https://semmalexx.github.io/invoicedock/) · [Download and run](https://github.com/SemmAlexx/invoicedock/releases/tag/v1.1.0) · [User guide](https://github.com/SemmAlexx/invoicedock/blob/e1ba1b402d0aaa1309e7effac952fbd8ae7f7ca9/docs/USER_GUIDE.md)

A document-first Node.js and React review bench with actual local Tesseract OCR
and PDF rasterization. The original invoice sits beside its continuous review
inspector. Includes source-row highlights, purchase-order / goods-received
matching, integer-cent checks, duplicate detection, versioned corrections, human
approval/rejection, cumulative quantity allocation and approved-only CSV export.

Verified with 23 domain/persistence checks, 22 Chromium/HTTP workflows and 63/63
field-group matches on seven controlled synthetic documents. Original OCR and
reviewer changes remain separate in exported evidence. Unknown-layout and blank
examples retain missing fields and cannot be approved.

This is a local single-operator reference, without live email/accounting
connections, payment execution or tax-compliance claims. The controlled OCR result
is not general accuracy on arbitrary or handwritten invoices.

[Explore actual document recognition, matching and review evidence →](https://github.com/SemmAlexx/invoicedock)

<a href="https://github.com/SemmAlexx/invoicedock"><img src="https://raw.githubusercontent.com/SemmAlexx/invoicedock/e1ba1b402d0aaa1309e7effac952fbd8ae7f7ca9/docs/images/overview.png" alt="Actual InvoiceDock local OCR workspace with a synthetic invoice, original rendered page, extracted fields and human review controls" width="800"></a>

## VaultRail — ERC-4626 Contract Evidence

**Local release 1.0:** [Watch the workflow](https://semmalexx.github.io/vaultrail/) · [Download and run](https://github.com/SemmAlexx/vaultrail/releases/tag/v1.0.0) · [User guide](https://github.com/SemmAlexx/vaultrail/blob/bd35e861d48c113331132e304d3f97f893ef27f6/docs/USER_GUIDE.md)

An original Solidity, Node.js and React laboratory running on an actual local
Anvil EVM. Includes an ERC-4626 vault built on OpenZeppelin, a deposit ceiling,
approved entry receivers, separate guardian/manager roles and actual timelock
scheduling, cancellation and execution. Inspect mined hashes, blocks and gas,
and export evidence from synthetic positions.

Verified with 22 unit/fuzz tests, three stateful invariant predicates across 8,192
handler calls, and 17 Chromium/HTTP workflows. Includes callback reentrancy,
fee-on-transfer rejection, pause with available exits, and early/replayed
operation refusal.

Mock tokens have no monetary value. This is a local reference, with no strategy,
earned yield, external DeFi adapter, mainnet deployment or independent audit claim.

[Explore the contracts, actual EVM evidence and reproducible checks →](https://github.com/SemmAlexx/vaultrail)

<a href="https://github.com/SemmAlexx/vaultrail"><img src="https://raw.githubusercontent.com/SemmAlexx/vaultrail/bd35e861d48c113331132e304d3f97f893ef27f6/docs/images/overview.png" alt="Actual VaultRail local EVM laboratory showing synthetic vault positions, deposit limits and real mined transaction evidence" width="800"></a>

## DirectoryGate — Identity Lifecycle Workspace

**Local release 1.0:** [Watch the workflow](https://semmalexx.github.io/directorygate/) · [Download and run](https://github.com/SemmAlexx/directorygate/releases/tag/v1.0.0) · [User guide](https://github.com/SemmAlexx/directorygate/blob/fc8fd427f832ce2e2c4410e4a024d77c2386e66f/docs/USER_GUIDE.md)

An original FastAPI and React application with actual local Keycloak OIDC sign-in
using authorization code and PKCE. Includes two isolated identity realms, a
documented SCIM 2.0 subset, directory-scoped credentials, Users/Groups lifecycle,
conditional ETag writes, atomic PATCH and server-side application sessions.

Verified with 24 Python checks and 15 actual Keycloak/Chromium workflows. A separate
SCIM HTTP client deactivates a signed-in person or removes workspace membership;
the existing application session is refused. Reactivation requires a fresh login.

All identities are synthetic. This is a local reference, with no Okta/Entra
certification, SAML, MFA setup, global provider logout or production hosting claim.

[Explore the real sign-in flow, provisioning and access-revocation evidence →](https://github.com/SemmAlexx/directorygate)

<a href="https://github.com/SemmAlexx/directorygate"><img src="https://raw.githubusercontent.com/SemmAlexx/directorygate/fc8fd427f832ce2e2c4410e4a024d77c2386e66f/docs/images/directory.png" alt="Actual DirectoryGate workspace after real local Keycloak sign-in, showing synthetic directory members and access groups" width="800"></a>

## CreditLens — Snowflake Compute Evidence

**Local release 1.0:** [Watch the workflow](https://semmalexx.github.io/creditlens/) · [Download and run](https://github.com/SemmAlexx/creditlens/releases/tag/v1.0.0) · [User guide](https://github.com/SemmAlexx/creditlens/blob/6293cbb51ee7cd17dbd1b283006cbc217f0d5467/docs/USER_GUIDE.md)

An original Python, FastAPI and React workbench for offline Snowflake-shaped CSV
metadata. Reconciles warehouse compute with decimal arithmetic, preserves null and
recent attribution as unknown, ranks query costs independently, and records source
references and fingerprints. Includes saved reports and HTML, JSON and CSV exports.

Verified with 26 Python checks and 14 Chromium workflows, including real file
imports, portable downloads and responsive layouts. All examples are synthetic.
The extraction SQL was reviewed against documentation but has not been executed
on a live Snowflake account. Cost scenarios are hypothetical, with no claimed
production savings or automatic account changes.

[Explore the compute review, evidence and local setup →](https://github.com/SemmAlexx/creditlens)

<a href="https://github.com/SemmAlexx/creditlens"><img src="https://raw.githubusercontent.com/SemmAlexx/creditlens/6293cbb51ee7cd17dbd1b283006cbc217f0d5467/docs/screenshots/overview.png" alt="Actual CreditLens workbench showing synthetic compute credits reconciled into attributed, idle and unknown amounts" width="800"></a>

## OpsRelay — Multi-workspace Operations Hub

**Local release 1.0:** [Watch the workflow](https://semmalexx.github.io/opsrelay/) · [Download and run](https://github.com/SemmAlexx/opsrelay/releases/tag/v1.0.0) · [User guide](https://github.com/SemmAlexx/opsrelay/blob/90d19053f92368b75a463ff321c4e63cef0c0d3b/docs/USER_GUIDE.md)

An original PostgreSQL, FastAPI and React application for signed order intake,
role-bound approvals and durable webhook delivery. Includes authenticated company
workspaces, PostgreSQL row-level policies, owner/operator/viewer permissions,
transactional outbox jobs, bounded retries, dead letters, replay and an audit trail.

Verified with 27 backend checks and 14 Chromium scenarios across two companies and
three roles. A native failure test kills the sender after the receiver accepts an
order; restart recovers the lease and returns the original receipt without repeating
the reference receiver's effect.

The demonstration uses synthetic orders and a separate actual local HTTP receiver.
Public hosting, external provider adapters, payment execution and production
availability are outside this release.

[Explore the workflow, crash-recovery evidence and operational handover →](https://github.com/SemmAlexx/opsrelay)

<a href="https://github.com/SemmAlexx/opsrelay"><img src="https://raw.githubusercontent.com/SemmAlexx/opsrelay/90d19053f92368b75a463ff321c4e63cef0c0d3b/docs/images/overview.png" alt="Actual OpsRelay PostgreSQL workspace showing signed orders, approval queues and recorded delivery outcomes" width="800"></a>

## CiteDesk — Local Document Q&A

**Local release 1.0:** [Watch the workflow](https://semmalexx.github.io/citedesk/) · [Download and run](https://github.com/SemmAlexx/citedesk/releases/tag/v1.0.0) · [User guide](https://github.com/SemmAlexx/citedesk/blob/15744a730c5ea1a272640849043dc84917c17235/docs/USER_GUIDE.md)

An original React / TypeScript and FastAPI knowledge workspace with PDF uploads,
MiniLM semantic search combined with SQLite FTS5, and actual local Qwen3 generation
through MLX. Answers link to inspectable source passages and original PDF pages.
Includes source selection, deduplication, conversation history, cancellation and
JSON evidence exports. An explicitly labeled source-quotes mode works without an LLM.

Verified English / Apple Silicon demonstration using synthetic documents. The
published model evaluation passed 15/17 checks and retrieved the expected page in
12/12 answerable cases; two invalid citation outputs were withheld with evidence
retained. Authentication and public service hosting are outside this demo.

[Explore the app, evaluation results and local setup →](https://github.com/SemmAlexx/citedesk)

<a href="https://github.com/SemmAlexx/citedesk"><img src="https://raw.githubusercontent.com/SemmAlexx/citedesk/15744a730c5ea1a272640849043dc84917c17235/docs/images/answer-evidence.png" alt="Actual CiteDesk local model answer with an inspectable PDF source passage and original page text" width="800"></a>

## AuditPilot — Browser Evidence Workspace

**Local release 1.0:** [Watch the workflow](https://semmalexx.github.io/auditpilot/) · [Download and run](https://github.com/SemmAlexx/auditpilot/releases/tag/v1.0.0) · [User guide](https://github.com/SemmAlexx/auditpilot/blob/f21a6c5043d27ed9ab3a9d3373d2a1ec04de3711/docs/USER_GUIDE.md)

An original React / TypeScript and FastAPI application with a SQLite run queue,
real Chromium observations and downloadable HTML, CSV and JSON reports.
Accept and reject run in separate fresh browser contexts. Includes CSV imports,
progress, cancellation, persistent history and a responsive evidence viewer.

The working demo is deliberately limited to three bundled synthetic consent
scenarios. It records cookie metadata, storage key names, request metadata and
actual screenshots; it does not scan arbitrary websites or certify legal compliance.
Verified with 15 contract checks, a native browser/restart scenario and 10 UI scenarios.

[Explore the application, real report and local setup →](https://github.com/SemmAlexx/auditpilot)

<a href="https://github.com/SemmAlexx/auditpilot"><img src="https://raw.githubusercontent.com/SemmAlexx/auditpilot/f21a6c5043d27ed9ab3a9d3373d2a1ec04de3711/docs/images/workspace.png" alt="Actual AuditPilot workspace showing a completed local Chromium audit across three synthetic consent scenarios" width="800"></a>

## QEVRION — Interactive 3D Website

An Astro, React and TypeScript website with a Three.js planet, scroll-driven
scenes and a validated, file-based catalog implementation.

**Highlights:** responsive navigation, WebGL/static fallbacks, reduced-motion
handling, and source, unit and browser checks.

Development snapshot: the public catalog is empty; no payment or account backend
is included.

[Explore the code and demo walkthrough →](https://github.com/SemmAlexx/qevrion-website)

<a href="https://github.com/SemmAlexx/qevrion-website"><img src="https://raw.githubusercontent.com/SemmAlexx/qevrion-website/d4495355805b2929e07a9ec9ba908f582f90bb9b/docs/images/home-desktop.png" alt="Actual desktop browser capture of the QEVRION website" width="800"></a>

## ReelPilot AI — Flutter Content Planning Prototype

A Flutter/Dart application for choosing a topic, platform, style and duration,
then reviewing a hook, script, caption and hashtags. Includes multilingual UI,
local settings history and a separate optional Python integration.

The default is a clearly labeled **offline template demo** with no provider calls.
The Python AI path is included; live model output is not claimed as verified.
The app does not render or publish videos, and account/payment controls are
presentation placeholders.

[Explore the app, backend and verification notes →](https://github.com/SemmAlexx/reelpilot-ai)

<a href="https://github.com/SemmAlexx/reelpilot-ai"><img src="https://raw.githubusercontent.com/SemmAlexx/reelpilot-ai/69da28f6baa6067da31c9ca2ed74c9aabb5aa716/docs/images/create-web-demo.png" alt="Actual Flutter web demo capture of the ReelPilot content creation form" width="260"></a>

## ScrapeFlow — Desktop Data Extraction

A Python / PySide6 desktop scraping prototype with configurable CSS fields,
pagination, HTTP and Chromium modes, and structured table results.

The public showcase includes a runnable synthetic catalog, two real native macOS
captures and observed records. A controlled run collected six records from two
pages; CSV, Excel and project-configuration round trips were checked. The desktop
application's source remains private; the repository documents the demonstration.

[Explore the desktop showcase and observed results →](https://github.com/SemmAlexx/scrapeflow-showcase)

<a href="https://github.com/SemmAlexx/scrapeflow-showcase"><img src="https://raw.githubusercontent.com/SemmAlexx/scrapeflow-showcase/22fa4b4f2cfa0eaefa485e3211cb331928e2cb0d/docs/images/native-results.png" alt="Actual native ScrapeFlow window showing six synthetic records from two local pages" width="800"></a>

## Open-source component maintenance

**Vue Range Slider (Vue 2).**

A focused contribution to the MIT-licensed
[xwpongithub/vue-range-slider](https://github.com/xwpongithub/vue-range-slider)
component. This is an attributed maintenance fork; the original component and API
are credited to their upstream authors.

**Work in this fork:** active touch-drag scroll handling, keyboard focus isolation,
event-listener cleanup, a reproducible local demo and 13 Chromium regression checks.
Vue 2 is legacy; mobile checks use browser emulation, not physical-device certification.

[Review the changes, attribution and interaction demo →](https://github.com/SemmAlexx/vue-range-slider)

**Vue Simple Range Slider (Vue 3 / TypeScript).**
An attributed maintenance fork of
[mohamadkhani/vue-simple-range-slider](https://github.com/mohamadkhani/vue-simple-range-slider),
by Mohamad Khani. This update corrects numeric slot values, uses scoped pointer
capture, cleans up component resources and provides a typed local demo with
component and browser checks. The underlying slider design remains upstream work.

[Review the Vue 3 component, real captures and verification →](https://github.com/SemmAlexx/vue-simple-range-slider)

---

**Technologies used in these repositories:** Astro, React, TypeScript, Node.js, C#, ASP.NET Core, Angular, EF Core, SignalR, Three.js,
Flutter, Dart, Python, FastAPI, PostgreSQL, SQLite, ONNX, MLX, PySide6, Vue and Playwright.

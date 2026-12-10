# Changelog

All notable changes to cynthus-documentation are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the versions follow
[Semantic Versioning](https://semver.org/). The Cynthus ecosystem release that bundles
each version is listed in the `cynthus` documentation repository.

Every pull request adds a line under `Unreleased`; a release renames that section to the
version and date.

## [Unreleased]

- Add account and sign-in user stories and their interfaces (#111).

- User stories for inventory management (issue 110, part of 107): `inventory-management.md` and its signals and API document `inventory-interfaces.md`, in `docs/features/user-stories/`.
- User stories for recipe management (issue 109, part of 107): `recipe-management.md` and its signals and API document `recipe-interfaces.md`, in `docs/features/user-stories/`.
- User stories for meal planning (issue 108, part of 107): `docs/features/user-stories/meal-planning.md` and the `index.md` of the user stories, linked from the Meal Planning section of the Feature Registry, with the signals and API documents for meal suggestions, meal plans and meal votes.
- Meal plans revision 2 (issue 105): a plan has a start date, an end date and a cadence, holds schedules, and schedules hold meals; schedules come from a list of configurations; custom options are advanced and refused until entitlements exist; plan recurrence and the series are withdrawn (ADR-015 Amendment 1) and slice S8 becomes a derived occurrences view; standard span 5 years. The Feature Registry and Signal Catalog follow with the schedule signals (cynthus-shared issue 201).
- ADR-015 (issue 91): owners hold every privilege and roles do not flow down; five plan roles granted per plan (plan_viewer, plan_contributor, plan_manager, plan_admin, plan_super_admin) over read, write, manage and grant; private meal plans readable by role holders (an exception to ADR-010), access requests on ADR-013 with decisions published as signals and not stored by the meal module, recurrence and the seams for invitations; pointers in ADR-010 and ADR-013. Feature Registry FT-MP-012 to 016 and a wider FT-MP-004. Signal Catalog: `public.meal.plan.requested`, `.responded`, `.access_requested`, `.access_answered`, `.access_changed`, `.access_revoked`, `internal.meal.plan.recurrence_due` and `.access_expiry_due`, new fields on the plan facts (published by `cynthus-meal`), reserved invitation names, and the `cynthus-meal` section in `signal-list-by-service.md` (214 signals). The meal plans design gains the 2026-12-04 revision.
- Partner service list design revised for ADR-013 decisions (issue 98): decisions are their own public signals (public.decision.event_request.*), are cached and not stored per service; new slices cynthus-shared 186 (decision model and DecisionPolicy), 187 (decision signals) and 188 (DecisionCache), and revised slices 181 (decided_request) and cynthus-commerce 15.
- Signal Catalog: partner service list (issue 99): the Feature Registry entry FT-SR-006 (List Partners), the signals `public.partner.service_list.requested` and `.responded` with sample payloads, and the matching entries and counts in `signal-list-by-service.md` (206 signals).
- Design document `docs/features/partner-service-list.md` (issue 98): the Partner service answers `public.partner.service_list.requested` through a shared decorator `SignalRouter` with dependency injection, an id-based `SignalEvent`, `SignalEventReader`, `EventHooks` and a `partner:read` check; slices cynthus-shared 176 to 181, cynthus-trust 87, cynthus-commerce 15 and cynthus 99.
- Meal plans design review (issue 90): the `workspace_owner_id` claim is split between cynthus-shared (S2) and Trust (S3, four token paths, after S2); S4 names the compose mounts; risk R14 (a token keeps its workspace owner until reissued).
- Design document `docs/features/meal-plans.md` (issue 90): meal plans with durations, frequencies, recurrence, templates, sharing by access request, plan roles and private plans, in a new `meal` module of cynthus-core; slices in cynthus 91, cynthus-shared 162 and 163, cynthus-trust 86, cynthus-core 252 to 257.
- Design document `docs/features/ecosystem-bootstrap.md` (issue 84): the cynthus-env script (install-prereqs, build, configure, run, test, remove, bus backend, accept-all); slices in cynthus-tools 5 to 10, cynthus-testing 23, cynthus-core 246.
- Design document `docs/features/axe-audit-script.md` (issue 81): the live, signed-in axe accessibility audit, run on a throwaway test stack on the cynthus VM; cynthus-tools issues 1 to 4.
- Engineering standards (issue 77): a module name may leave out one word of the class name when it is the parent directory; only modules with logic need their own unit test module.
- Coverage gate (issue 74): CI runs the tests with `--cov-branch` and `.github/scripts/check_coverage.py` checks 90 percent of lines and 80 percent of branches separately.
- Design for the persistence layer abstraction (issue 71): `docs/features/persistence-layer.md`.
- Unix line endings (issue 68): `.gitattributes` (`* text=auto eol=lf`), `.editorconfig`, every text file committed with LF, and a CI check (`.github/scripts/check_line_endings.py`) that rejects CRLF.
- ADR-014 (issue 61): each segment keeps its own database and cache so it can run alone during an attack or an outage; ADR-012 (`cynthus-storage`) is Superseded; `docs/infrastructure.md` states the isolation.
- Infrastructure versions and first-time setup (issue 59): `docs/infrastructure.md` records the PostgreSQL, Redis, RabbitMQ, mail sink and Service Bus emulator versions, each segment's database and cache, and the order to start a stack; linked from `docs/README.md`.
- Standard README structure (issue 57): `check_markdown.py` (and its copy in `templates/repo`) fails a root `README.md` whose headings are not Description, Prerequisites, Installation, Minimal configuration, Gotchas and More documentation, after one level 1 heading. New `templates/repo/README.md` model; the standards describe the rule; this repository's README follows it.
- Documentation for screen readers (issue 55): Markdown is ASCII only, has no tables (lists instead), names the language of every code block, and `README.md` has the standard name. `.github/scripts/check_markdown.py` now enforces this, and checks that relative links resolve, in the `docs-lint` job; markdownlint covers every Markdown file. The diagrams and tables in the signal, feature and ADR documents became lists; the archive was converted from Windows-1252 to ASCII (the damaged characters are repaired); an empty archived file (`Cynthus-ArchitectureDesignDocument-20260602-V4.md`) was removed; the engineering standards describe the rules.
- Added ADR-012 (a `cynthus-storage` repository: one Postgres server with a database and role per consumer, a private network per consumer, Auth's Redis kept separate) and ADR-013 (access requests: append-only decisions, conditions as their own records with expiry of 5 days for access requests and 7 for collaboration requests, and the rule that nobody grants a privilege they lack). Issues 48 and 49.
- Added ADR-011, the rules for defaults (one per kind per workspace, one default shelf per location, shelf fill orders), soft deletes everywhere except data-removal requests, and how the registration-to-first-use workflow tests run (test_* schemas, mocked API schema, in-memory broker). Issue 46.
- Added ADR-010, the tenant model: the tenant is the boundary (personal or organizational), a parent tenant with the same owner bridges an owner's tenants and holds no workspaces, an owner never gets owner rights through another user's token, billing accounts are separate and attached per tenant, and `tenant_id` replaces `organization_id` additively. Issue 44.
- Corrected ADR-008: the Domain container reduces broker connections on RabbitMQ only; the Azure Service Bus SDK opens a connection per sender and per receiver, so on the emulator the full stack (about 17 connections) exceeds the cap of 10 and only a subset (9 connections on Aries) fits. Issue 42.
- Added ADR-009, the design for one Service object (identity in `cynthus.core`, runtime in `cynthus.service`) and one layout for every service package, building on shared issue 93; left the tenant and organization vocabulary for a separate decision. Amended ADR-008 (handler time limit 60 s, shared subscriber, link to ADR-009). Issue 40.
- Added ADR-008, the design for running inventory, profile, shopping and logistics as one hosting container chosen by `SERVICES`, with Recipe, Auth, the gateways and the Celery services kept separate; includes the measurements, the settled questions and the work plan. Issue 38 (core issue 184).
- The draft 1.0 release manifest now pins cynthus-shared v0.11.1 (selectable signal broker) and records that the dev stack has run on RabbitMQ. Issue 36.
- Added ADR-007, the decision to make the signal broker selectable by environment (`SIGNAL_BROKER`: Azure Service Bus by default, or RabbitMQ). It records the RabbitMQ topology (topic exchange, quorum queue per subscription, dead-letter queues, delivery limit, publisher confirms), the behaviour both brokers must share, and what RabbitMQ lacks. ADR-006 is marked partly superseded and engineering standards section 6 now describes the selectable broker.
- Added the ecosystem release manifest: `releases/README.md` explains the versioning scheme (ecosystem manifest, per-app SemVer, a separate signal schema version) and `releases/1.0.md` is the draft 1.0 set pinning every repo's current tag.

## [0.1.0] - 2026-11-10

- Align documents with the messaging-library model; add cynthus-device (#13)
- Render behavioural namespace tests (#6)
- Catalog the Shopping signals and document the Shopping design (#27) (#29)
- Catalog the chat message requested and generated signals (#24)
- Catalog the inventory owner added and removed facts (#21)
- Add the profile signals to the signal catalog (#19)
- Add the identity audit signals to the signal catalog (#17)
- Add inventory shelf signals to the signal catalog (#15)
- Consolidate master design documents (#10)
- Reorganize design documents into master PRD, architecture and roadmap (#8)
- Establish the Cynthus engineering workflow (#1) (#2)
- Add architecture notes and the cross-repository test tooling
- Initial commit

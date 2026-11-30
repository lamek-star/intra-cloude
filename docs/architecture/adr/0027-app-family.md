# ADR-0027: The IntraForge app family -- one shared kit, one registry, one design

Status: accepted (2026-11-30); Phase 0 in progress.

## Problem

The owner ordered seven new applications to sell, all inside IntraForge with one look: CRM, employee management,
accounting (TallyPrime-style, original), library, student management, storage (NAS) and an internal phone system.
Spare Parts proved the service-application model (ADR-0018), but each new app type touches about eight places
(app type, model choice, deployment, secrets, roles, feature group, kit compose service, proxy route), and its UI and
platform code live inside the Spare Parts repository.

## Decision

1. **One repository, `intraforge-apps`** (npm workspaces):
   - `packages/ui` (`@intraforge/ui`): the design system taken from Spare Parts' glass look -- tokens (dark default,
     light), shell (sidebar, top bar, greeting), tables, forms, dialogs, charts, list pages, PDF documents, access
     requests, i18n provider with shared base messages. Languages English, Arabic (RTL), Tigrinya; Amharic dormant.
   - `packages/app-kit` (`@intraforge/app-kit`): the server side -- errors, ids, money, validation, HTTP router with
     the security headers/CSRF/session cookie, the IntraForge client (identity introspection and sign-out, audit
     relay, files, configuration, Pay, access requests, capabilities), PostgreSQL connection and migrations.
   - `apps/<key>`: one Next.js app per product, built into its own image.
   New apps run on IntraForge only (no standalone SQLite mode): one PostgreSQL schema each, provisioned by
   IntraForge (ADR-0018).
2. **One registry** in IntraForge, `service_apps/family.py`: per app its key, URL slot, product name, roles
   (capability sets), feature group and config defaults. App types, deployments, the roles catalog and feature-group
   membership are derived from it; the kit derives the compose service, secrets and proxy route from the same list.
   Adding an app = one entry + its image.
3. **Names:** each app ships with a product name; the installer chooses the display name when installing (and may
   change it in the app's settings), as Spare Parts' shop name already works.
4. **Shared people:** employees are IntraForge members; customers and suppliers become one shared directory used by
   CRM, accounting and Spare Parts (decided in the CRM phase, its own ADR section).
5. **Order:** CRM, employee management, accounting, library, student management, storage (NAS), phone (internal
   calls). Storage and phone add new components and get their own ADRs before building; the student app includes
   safeguarding (moderation, no unsupervised adult-to-minor private messages, reporting, audit) from its first slice.
6. **Every app follows the same eight steps:** requirements (owner confirms) -> screens (owner confirms) -> data model,
   permissions, ADR section -> first vertical slice -> all features -> tests (server, browser, three languages,
   cross-organization isolation) -> guides and mentor cards -> kit, install, pilot.

## Consequences

- One design change reaches every app; one security fix in the kit reaches every app.
- Spare Parts keeps its own repository for now; it may move onto `@intraforge/ui` later.
- The registry change is the only platform change per app, so a new app is reviewed in one place.

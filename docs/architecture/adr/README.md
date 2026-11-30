# Architecture Decision Records

| ADR | Title | Status |
|---|---|---|
| [0001](0001-control-plane-data-plane-separation.md) | Separate control plane (Django) from data plane (PostgreSQL + object storage) | Accepted |
| [0002](0002-backend-framework-django-drf.md) | Backend framework — Django + DRF, modular apps | Accepted |
| [0003](0003-authentication-strategy.md) | Authentication strategy — Django-native first, OIDC-ready interface | Accepted |
| [0004](0004-object-storage-abstraction.md) | S3-compatible object storage abstraction, MinIO locally | Accepted |
| [0005](0005-tenant-database-isolation-strategy.md) | Tenant database isolation — schema-per-organization | Accepted |
| [0006](0006-deployment-orchestration-docker-compose-first.md) | Deployment orchestration — Docker Compose first, Kubernetes deferred | Accepted |
| [0007](0007-frontend-framework-nextjs-react.md) | Frontend framework — TypeScript + React, Next.js where appropriate | Accepted |
| [0008](0008-permission-model-capability-based.md) | Capability/permission-based authorization, not hard-coded roles | Accepted |
| [0009](0009-external-database-connector-modes.md) | External database integration — distinct connected vs imported modes | Accepted |
| [0010](0010-async-job-processing-celery-redis.md) | Asynchronous job processing — Celery + Redis | Accepted |
| [0011](0011-valkey-over-redis.md) | Use Valkey instead of Redis for the broker/cache (licensing) | Accepted |
| [0012](0012-windows-deployment-architecture.md) | Windows deployment — installer-managed WSL2 appliance (default) + Control Center/customer-managed Linux host (Business/Enterprise) | Accepted |
| [0013](0013-docker-engine-bundled-in-wsl2-rootfs.md) | Bundle Docker Engine into the WSL2 rootfs, release-pinned not live-updated | Accepted |
| [0014](0014-app-platform-foundation.md) | Separate App Platform definitions, immutable versions, independent instances, and capabilities | Accepted for Phase 1 |
| [0015](0015-runtime-provisioning.md) | Resumable runtime provisioning and protected schema ownership | Accepted for Phase 2 provisioning |
| [0016](0016-tenant-operation-journal.md) | Tenant operation journal and quantity ledgers | Accepted for Local Edition |
| [0017](0017-inventory-operation-authority.md) | Business-operation authority over stock (sell / receive / adjust / transfer) | Accepted |
| [0018](0018-service-applications.md) | Service applications: separately deployed apps on IntraForge storage, identity and audit | Accepted |
| [0025](0025-feature-groups.md) | Feature groups: chosen in Setup, changed by the Super Administrator, refused by the server | Accepted |
| [0026](0026-app-access-requests.md) | Access requests from each app, approved by an administrator, confirmed by a single-use link; the owner's phone approver | Accepted |
| [0027](0027-app-family.md) | The IntraForge app family: one shared kit, one registry, one design | Accepted |

New architecturally significant decisions get a new numbered ADR here
rather than silently changing behavior described in an existing one.

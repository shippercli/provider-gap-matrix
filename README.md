# Provider Gap Matrix

## Goal

Map current provider coverage, identify missing deployment models, and clarify where Shipper appears narrower than it should.

## Current providers

| Provider | Category | Primary model |
| --- | --- | --- |
| Ploi | Server panel | Managed VPS / server deployments |
| Laravel Forge | Server panel | Laravel-oriented server deployments |
| EasyPanel | App/server panel | Managed application and service deployments |
| cPanel | Shared hosting panel | Shared hosting deployments |
| Coolify | App/server panel | Self-managed container application deployments |
| FTP / FTPS | File transfer | Prebuilt artifacts on existing hosting |
| VitoDeploy (beta) | Server panel | Existing Git-backed sites |

## Distribution and verification

| Provider | Stable installation | Stable CLI operations | Live deployment evidence |
| --- | --- | --- | --- |
| FTP / FTPS | [`1.0.0`](https://github.com/shippercli/provider-ftp/releases/tag/v1.0.0) via Composer's Git driver | Validate, plan, apply, destroy, status | [Release CI](https://github.com/shippercli/provider-ftp/actions/runs/45862668898) passed on PHP 8.3–8.5 with 74 unit tests and real disposable FTP/explicit FTPS servers. A fresh public tagged installation with CLI v1.0.10 passed validate, plan, apply, status and destroy, including redeploy, stale-file cleanup, numeric filenames and preservation of unrelated files. TLS negatives cover untrusted CA and hostname mismatch. Hosting-specific compatibility remains beta; no external hosting account is claimed as verified. |
| cPanel | Packagist [`1.2.5`](https://packagist.org/packages/shippercli/provider-cpanel#v1.2.5) | Validate, plan, apply, destroy, status, logs, rollback | Published v1.2.5 with CLI v1.0.10 passed live deployment, redeploy, status, logs, rollback, subdomain lifecycle and destroy checks. Read-only inventory verified that CLI destroy removed the deployment and, in a separate account-resource run, the managed TXT record. A clean Composer install resolved v1.2.4 with CLI v1.0.7. The release corrects the custom SSL install request. Live Laravel, raw PHP, and Ruby Rack fixtures verified custom certificate installation, the exact issued leaf and application response over trusted origin HTTPS, the application response over trusted public HTTPS, and fixture-scoped challenge cleanup. Clean Composer and GitHub Action installs of v1.2.3 with CLI v1.0.5 validated, planned, deployed, and checked a live raw HTML fixture. The v1.2.0 release commit passed the live interrupted-deploy retry check. CLI v1.0.6 with provider v1.2.3 passed the live redeploy, backup, status, logs command, rollback, subdomain lifecycle, destroy, and account-resource teardown checks. Node.js and Python Passenger startup remain unverified. |
| Ploi | [`2.0.0`](https://github.com/shippercli/provider-ploi/releases/tag/v2.0.0) via Composer's Git driver | Validate, plan, apply, destroy, status, logs | CLI v1.0.6 installed the tagged provider through [Composer](https://github.com/shippercli/cli/pull/169) and validated its fixture through the [published GitHub Action](https://github.com/shippercli/actions/actions/runs/43291108683). Live operations require a disposable Ploi target. |
| EasyPanel | Packagist [`2.1.0`](https://packagist.org/packages/shippercli/provider-easypanel#v2.1.0) | Validate, plan, apply, destroy, status, logs | CLI v1.0.6 and provider v2.1.0 passed the published [Composer and GitHub Action Redis deployments](https://github.com/shippercli/provider-easypanel/actions/runs/43286913807), including authenticated Redis PING over trusted HTTPS and project removal. Both install paths also passed authenticated queries over trusted HTTPS, status, logs, and project removal for [MySQL](https://github.com/shippercli/provider-easypanel/actions/runs/43304680664), [MariaDB](https://github.com/shippercli/provider-easypanel/actions/runs/43305215848), [PostgreSQL](https://github.com/shippercli/provider-easypanel/actions/runs/43302680437), and [MongoDB](https://github.com/shippercli/provider-easypanel/actions/runs/43302151449). An [image-based preview run](https://github.com/shippercli/provider-easypanel/actions/runs/43288781847) verified orphan dry-run, exact removal, and preservation of a separate preview. Both published install paths also passed [public Git deployment over HTTPS and project removal](https://github.com/shippercli/provider-easypanel/actions/runs/43294122244). Both published install paths also passed [scheduled jobs](https://github.com/shippercli/provider-easypanel/actions/runs/43295458518) and [queue workers](https://github.com/shippercli/provider-easypanel/actions/runs/43295653031), including runtime checks and cleanup. The separate [connected GitHub-source fixture on main](https://github.com/shippercli/provider-easypanel/actions/runs/43295106806) returned HTTP 400 at deployment and verified project removal. |
| Forge | [`1.0.0`](https://github.com/shippercli/provider-forge/releases/tag/v1.0.0) via Composer's Git driver | Validate, plan, apply, destroy, status, logs | CLI v1.0.6 installed the tagged provider through [Composer](https://github.com/shippercli/cli/pull/169) and validated its fixture through the [published GitHub Action](https://github.com/shippercli/actions/actions/runs/43291108683). Live operations require a disposable Forge target. |
| Coolify | [`1.0.9`](https://github.com/shippercli/provider-coolify/releases/tag/v1.0.9) via Composer's Git driver | Validate, plan, apply, destroy, status, logs, rollback | On Coolify 4.7.5, a clean Composer install of CLI and provider v1.0.7 verified public Git static deployment and redeploy on the same application, status, HTTP content after both deploys, invalid-config rejection before changes, and scoped teardown. Provider v1.0.7 also verified explicit and automatic nginx image rollback with HTTP confirmation before return, and standalone Dockerfile failed-build reporting, corrected retry on the same application, and scoped teardown. Provider [v1.0.6](https://github.com/shippercli/provider-coolify/releases/tag/v1.0.6) verified standalone Dockerfile redeployment with changed content. Clean Composer installs of CLI and provider v1.0.7 also verified all nine documented database types: SQLite, PostgreSQL, MySQL, MariaDB, MongoDB, Redis (Valkey 9), ClickHouse, Dragonfly, and KeyDB. Each test rejected malformed configuration without changing inventory, reported a failed image deploy, reused the same app and database on corrected retry, retained the database on repeat apply, and restored the original inventory on teardown. SQLite data persisted across applies. The other eight databases accepted authenticated connections from the app network. The published Action pinned to the same CLI and provider versions also passed the Redis fixture’s failed image deploy, corrected retry, and cleanup. A clean Composer install of CLI v1.0.7 and provider v1.0.8 verified a custom Compose stack alongside an HTTP-serving nginx application, component logs and status, repeat apply retaining the service UUID, and scoped teardown. Invalid YAML was rejected before inventory changed. The same published packages verified automatic and manual task execution on the primary app and a named Compose component. Status reported successful executions, redeploy retained the task UUIDs in the automatic scheduling fixtures, and destroy removed the tasks. A clean Composer install with provider v1.0.9 deployed a standalone Dockerfile Laravel queue worker, ran a real database job, and verified worker status and logs. Redeploy cleared a seeded legacy runtime entrypoint, started the updated command on the same worker UUID, and scoped destroy restored the original inventory. Private GitHub App and deploy-key deployments still need live verification. |
| VitoDeploy | Beta only: [`0.1.0-beta.1`](https://github.com/shippercli/provider-vitodeploy/releases/tag/v0.1.0-beta.1) via Composer's Git driver | None. The beta exposes validate, plan, apply and status. Destroy always refuses. | Integration tests run against the VitoDeploy 4.3.0 API in-process with simulated SSH. Network transport and deployment to a live server remain unverified. |

The [pinned reusable workflow](https://github.com/shippercli/actions/blob/edaaf1e8c76bfb75db6a0205697e72208023bee2/.github/workflows/shipper.yml) passed validate, plan and deploy against isolated Coolify 4.7.5 with CLI 1.0.7 and provider 1.0.9. A local act 0.2.97 runner used the forwarded URL, API token, server UUID and project UUID. The nginx fixture served the expected HTTP page, and fixture cleanup restored the original project, application and service inventory. [GitHub-hosted CI](https://github.com/shippercli/actions/actions/runs/43349336316) covers synthetic Coolify validation.

A separate Coolify 4.7.5 fixture required an SSH deploy key to read a private Git repository. A clean Composer install of CLI 1.0.7 and provider 1.0.9 verified deployment, exact HTTP content, status, same-application redeploy, and inventory restoration after destroy. The pinned reusable workflow also passed validate, plan, deploy, and HTTP verification through local act against a separate private SSH fixture. Live verification still requires a GitHub-hosted runner and a private GitHub fixture for GitHub deploy-key and GitHub App authentication.

The capability table below compares the original four providers at source level.
See the [Coolify coverage notes](https://github.com/shippercli/provider-coolify/tree/v1.0.9#coverage)
for the tagged release's capabilities and limitations.

FTP/FTPS deploys prebuilt files only. It requires MLSD, overwrite-by-rename support and an initially empty dedicated non-root directory. Status reads the journal, not runtime health. There is no rollback, remote build, domain/TLS provisioning or runtime management. Deployments are not atomic across files. See the [tagged operations guide](https://github.com/shippercli/provider-ftp/blob/v1.0.0/docs/operations.md).

## Coverage by deployment model

| Deployment model | Covered | Providers | Gap severity |
| --- | --- | --- | --- |
| Managed server panel | Yes | Ploi, Forge, EasyPanel, VitoDeploy (beta, existing sites only) | Low |
| Shared hosting panel | Yes | cPanel | Medium |
| FTP / FTPS file deployment | Yes | FTP / FTPS (prebuilt files only) | Low |
| Generic SSH / raw server | No | None | High |
| PaaS app platform | No | None | High |
| Frontend / static platform | No | None | High |
| Container-native platform | Partial | Coolify, EasyPanel (image and public Git deployments) | Medium |
| Kubernetes | No | None | High |
| Preview-environment-first platform | No | None | Medium |

## Coverage by capability

Legend:

- `Yes`: first-class support should exist
- `Partial`: provider-dependent or uneven
- `No`: not covered today

| Capability | Ploi | Forge | cPanel | EasyPanel | Overall gap |
| --- | --- | --- | --- | --- | --- |
| App deployment | Yes | Partial | Yes | Yes | Medium |
| Domain management | Yes | Yes | Yes | Yes | Low |
| SSL certificates | Yes | Yes | Partial | Yes | Low |
| Database provisioning | Yes | Yes | Yes | Yes | Low |
| Environment variables | Yes | Yes | Yes | Yes | Low |
| Server lifecycle | Partial | No | No | No | High |
| PHP runtime configuration | Yes | No | Yes | No | Medium |
| Custom NGINX configuration | Yes | No | No | No | Medium |
| Queue / worker management | Yes | Yes | No | Yes | Low |
| Daemon / process supervision | Yes | Yes | No | No | Medium |
| Cron / scheduled jobs | Yes | Yes | Yes | Yes | Low |
| App resource limits | No | No | No | No | High |
| Service mounts | No | No | No | No | High |
| Preview environments | Partial | Partial | Partial | Partial | Medium |
| Multi-service apps | No | No | No | Partial | High |
| Container image deploys | No | No | No | Yes | High |
| Rollbacks | No | No | Partial | No | High |
| Logs / runtime status | Partial | Yes | Partial | Partial | Medium |

## Strategic observations

1. Current providers cluster around similar infrastructure assumptions.
2. The catalog is stronger for classic web hosting than for modern multi-service app platforms.
3. Shipper still risks sounding PHP-hosting oriented because the supported providers skew toward that ecosystem.
4. The product story becomes much stronger once SSH, Vercel, and one PaaS provider are added.

## Highest-priority gaps

1. Generic server deployments without a panel
2. Frontend and static hosting
3. PaaS application hosting
4. Multi-service application support
5. Clear rollback and preview-environment support model

## Recommended additions

| Provider | What gap it closes |
| --- | --- |
| SSH / Generic Server | True provider-agnostic fallback |
| Vercel | Frontend, static, edge workflows |
| Railway | PaaS apps, workers, managed services |
| Render | PaaS apps, web services, cron jobs |
| Kubernetes | Portable orchestration layer |

## Messaging implication

Website and docs should describe Shipper as:

- deployment-model agnostic
- provider-capability aware
- able to support different stacks depending on provider support

They should avoid implying:

- PHP-only deployments
- Git-required workflows
- panel-only infrastructure support

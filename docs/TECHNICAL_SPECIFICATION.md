# Proposal: Argo CD ApplicationSet PoC with One Helm Chart per Service

**Repository:** `https://github.com/sadoha/argocd-helm-apps-poc.git`
**Branch:** `main` (PoC branch: `poc/group-appsets`)
**Status:** Proposal
**Date:** 2026-12-02

---

## 1. Goal

Deploy services, grouped by team, in several environments. Every service has its own Helm chart and one `values.yaml` per environment.

- **One chart per service:** `product-charts/<group>/<service>/` holds all templates of that service. The four charts are intentionally independent (no shared chart, no library chart).
- **Argo CD side:** `ApplicationSet`s and `AppProject`s only. The service `Application`s come from the environment `ApplicationSet`; no chart renders an `Application`.
- **Environment first:** `argocd/environments/<env>/` holds everything of one environment: its `ApplicationSet`, the `AppProject` of each group, and the values of every service.
- **Sync waves only in the charts:** they order the resources of one service (ConfigMap and Secret before Deployment).
- **Minimal:** no HPA, Ingress, CronJob, or `templatePatch`.
- **Official Argo CD fields and patterns only.**

---

## 2. Architecture

![Architecture](architecture.svg)

| Level | Folder or object | What happens |
| --- | --- | --- |
| 1 | `argocd/bootstrap/` | `ApplicationSet` `bootstrap-environments` creates `Application` `bootstrap-<env>` for every folder in `argocd/environments/`. |
| 2 | `argocd/environments/<env>/` | `bootstrap-<env>` installs `appset.yaml` (`ApplicationSet` `<env>-apps`) and `<group>/project.yaml` (`AppProject` `<env>-<group>`). The service `values.yaml` files are not installed: level 3 reads them. |
| 3 | `<env>-<group>-<service>` | `<env>-apps` creates one `Application` per service. It renders the chart `product-charts/<group>/<service>` with the `values.yaml` of the service into namespace `<env>-<group>-app`. |
| Source | `product-charts/<group>/<service>/` | One chart per service, read from Git at the ref of the service in the environment. |

An `ApplicationSet` template produces only `Application`s (`spec.template` has just `metadata` and `spec`), so it cannot create an `AppProject`. The `bootstrap-<env>` `Application`s deliver the `AppProject`s and the environment `ApplicationSet`.

---

## 3. Repository layout

```text
argocd-helm-apps-poc/
├── README.md
├── .gitignore
├── docs/
│   ├── TECHNICAL_SPECIFICATION.md
│   ├── architecture.svg
│   └── release-process.svg
├── argocd-install/
│   └── values.yaml                     # Argo CD install values (local cluster)
│
├── argocd/                             # === ARGO CD SIDE ===
│   ├── bootstrap/                      # Level 1
│   │   └── bootstrap-environments.yaml # ApplicationSet: bootstrap-environments
│   └── environments/                   # Level 2 (one folder per environment)
│       ├── dev/
│       │   ├── appset.yaml             # ApplicationSet: dev-apps
│       │   ├── backend/
│       │   │   ├── project.yaml        # AppProject: dev-backend
│       │   │   ├── api-orders/values.yaml
│       │   │   └── api-users/values.yaml
│       │   └── frontend/
│       │       ├── project.yaml        # AppProject: dev-frontend
│       │       ├── nginx-docs/values.yaml
│       │       └── nginx-portal/values.yaml
│       ├── test/                       # same layout as dev
│       └── prod/                       # same layout as dev
│
└── product-charts/                     # === CHART SOURCE ===
    ├── backend/
    │   ├── api-orders/                 # one chart per service
    │   │   ├── Chart.yaml
    │   │   ├── values.yaml             # chart defaults
    │   │   ├── values.schema.json
    │   │   └── templates/
    │   │       ├── _helpers.tpl
    │   │       ├── configmap.yaml      # sync-wave -1
    │   │       ├── deployment.yaml     # sync-wave 0
    │   │       └── service.yaml
    │   └── api-users/                  # same layout
    └── frontend/
        ├── nginx-docs/                 # same layout, plus templates/secret.yaml (sync-wave -1)
        └── nginx-portal/               # same layout as nginx-docs
```

---

## 4. Specification

### 4.1. Level 1: `argocd/bootstrap/bootstrap-environments.yaml`

- `ApplicationSet` `bootstrap-environments` in namespace `argocd`; Go templates with `missingkey=error`.
- Generator `git.directories`: `argocd/environments/*` on `main`. The path is matched with Go `path.Match`, where `*` does not cross `/`: only `dev`, `test`, and `prod` match, not the group folders below them.
- Template: `Application` `bootstrap-{{.path.basename}}` in project `default`; source is the environment folder with `directory.recurse: true` and `directory.include: '{appset.yaml,*/project.yaml}'`. The pattern is matched against the path relative to the environment folder, so the `values.yaml` files are not installed; destination namespace `argocd`.
- `manifest-generate-paths` limits regeneration to `appset.yaml` and `*/project.yaml`.
- `automated` sync (`prune`, `selfHeal`), `ApplyOutOfSyncOnly=true`, `preserveResourcesOnDeletion: true`.

### 4.2. Level 2: `argocd/environments/<env>/`

- `<group>/project.yaml`: `AppProject` `<env>-<group>`. It has no sync wave (waves live only in the charts): if the `ApplicationSet` is applied first, the controller creates no `Application` for a missing project and retries after 3 minutes. `sourceRepos`: this repository. `destinations`: `https://kubernetes.default.svc`, namespace `<env>-<group>-app` only. `clusterResourceWhitelist`: `Namespace` (needed by `CreateNamespace`).
- `appset.yaml`: `ApplicationSet` `<env>-apps`, generator `list` with one element per service. Template:
  - `Application` `<env>-{{.group}}-{{.service}}` in project `<env>-{{.group}}`, destination namespace `<env>-{{.group}}-app`;
  - source: this repository at `{{.targetRevision}}`, `path: product-charts/{{.group}}/{{.service}}`;
  - Helm: release name `{{.service}}`, `valueFiles: /argocd/environments/<env>/{{.group}}/{{.service}}/values.yaml` (a leading `/` is the repository root), parameter `environment`;
  - `automated` sync (`prune`, `selfHeal`), `CreateNamespace=true`, `ApplyOutOfSyncOnly=true`.

```yaml
generators:
  - list:
      elements:
        - group: backend
          service: api-orders
          targetRevision: refs/tags/v0.1.0
        # ... one element per service
```

`targetRevision` is the release ref of the service in this environment: branch `refs/heads/release-<X.Y>` (dev, test) or tag `refs/tags/v<X.Y.Z>` (prod), see section 6.

### 4.3. Service `values.yaml`

One file per service and environment: `argocd/environments/<env>/<group>/<service>/values.yaml` (here `prod/backend/api-orders`).

```yaml
version: 0.1.0
replicaCount: 2
```

| Key | Meaning |
| --- | --- |
| `version` | Required; shown by `GET /` of the service |
| other keys | Any chart value (`replicaCount`, `image`, `port`, `resources`, `auth`) overrides the chart default for this service in this environment |

`environment` comes from `appset.yaml` as a Helm parameter. Precedence: chart `values.yaml` < service `values.yaml` < parameter.

### 4.4. Charts `product-charts/<group>/<service>/`

- Resources: `ConfigMap` (nginx config and `index.json`), `Deployment`, `Service`; the frontend charts add a `Secret` (Basic Auth, from `auth.htpasswd`).
- Sync waves, set only in the templates: `ConfigMap` and `Secret` `-1`, `Deployment` `0`; `Service` has no annotation (wave `0`). Argo CD syncs the lowest wave first and moves on when the resources are Healthy, so the configuration exists before the pods start. No `Application`, `AppProject`, or `ApplicationSet` carries a wave.
- Inputs without defaults: `environment` (`dev`, `test`, `prod`) and `version`.
- `values.schema.json` validates them and the overrides: unknown keys, port range `1024`-`65535`, image tag other than `latest`, bcrypt hash format.
- The Chart name is the resource name (`nginx-portal`, `api-orders`), the release name is set to the service name by the `Application`.
- The charts are copies of one template set: a change to all services is made in four places.

### 4.5. Dependencies between services

- There are none: every service is a separate `Application` and syncs independently. Waves order only the resources inside one service.
- If an order between services is needed later, set `argocd.argoproj.io/sync-wave` on the `Application`s in `appset.yaml` and restore the `Application` health check (`resource.customizations.health.argoproj.io_Application` in `argocd-cm`); the PoC does not need it.

### 4.6. Update isolation

Rule: a change reaches only the `Application`s that render differently.

| Change | Reaction | Other Applications |
| --- | --- | --- |
| `targetRevision` of one service in the `appset.yaml` of an environment | The `Application` of that service and environment moves to the new ref | Other services and environments untouched |
| Service `values.yaml` edited on a followed ref | Only the `Application` whose file changed re-renders | Other services and environments untouched |
| New commit on `main` | None for the environments: none follows `main` | Untouched |
| New commit on `release-<X.Y>` | `Application`s following the branch re-render; only changed manifests are synced | Environments on other refs untouched |
| New tag created | None until `appset.yaml` points to it | Untouched |
| Service `values.yaml` edited on `main` | `bootstrap-<env>` is not refreshed (`directory.include` + `manifest-generate-paths`) | Untouched |
| `project.yaml` or `appset.yaml` edited | Only the `bootstrap-<env>` of that environment; after an `appset.yaml` edit the `ApplicationSet` regenerates the 4 `Application`s, and only the changed one differs | The other environments untouched |

Rules:

- Pin prod to a tag; dev and test may follow a `release-<X.Y>` branch. Never move or delete a published tag.
- Keep every `values.yaml` valid: an invalid file fails only the `Application` of its service.
- Keep `RollingSync`, which would couple `Application`s, disabled.
- An `AppProject` exists per environment and group (`<env>-<group>`), so a group cannot deploy into the namespace of another group or environment. No project allows the `argocd` namespace.

---

## 5. Workload

Services of the PoC, all on `nginx/nginx-unprivileged` (port `8080`, pinned tag in each chart `values.yaml`):

| Group | Services | Resources | Purpose |
| --- | --- | --- | --- |
| `frontend` | `nginx-portal`, `nginx-docs` | `ConfigMap`, `Secret`, `Deployment`, `Service` | The same JSON on `/` behind Basic Auth, open `/healthz` |
| `backend` | `api-orders`, `api-users` | `ConfigMap`, `Deployment`, `Service` | JSON with service name, environment, and version on `/`, open `/healthz` |

- `replicaCount` is `1`, `1`, `2` for dev, test, prod (set in every service `values.yaml`).
- Basic Auth (frontend): `auth.htpasswd` in each frontend service `values.yaml` holds a static bcrypt hash (demo user `demo` / `poc-demo-password`) that becomes a `Secret`. `auth_basic` is set only in `location /`; `location = /healthz` stays open.
- `Deployment`: `checksum/config` annotation (and `checksum/secret` with Basic Auth), probes on `/healthz`, requests and limits, `revisionHistoryLimit: 1`.
- Hardening: non-root user, read-only root filesystem, no capabilities, `RuntimeDefault` seccomp, no service account token, `emptyDir` on `/tmp`.

---

## 6. Release and promotion

A release is a branch cut from `main`. Environments only point at it: dev and test follow the branch, prod is pinned to a tag. The pointer of a service in an environment is its `targetRevision` in `argocd/environments/<env>/appset.yaml`; the chart and the service `values.yaml` file are read at that ref, so they belong to the release.

![Release process](release-process.svg)

| Ref | Content | Followed by |
| --- | --- | --- |
| `main` | Development: the charts, service `values.yaml` files, and the pointers in `appset.yaml` | No environment |
| `release-<X.Y>` | Cut from `main` when the scope is fixed; fixes only | dev, test |
| Tag `v<X.Y.Z>` | Immutable point of a release | prod |

### 6.1. Scenario

Example for `api-orders` (group `backend`). From step 1, every step includes one pull request to `main` that changes one line (the `targetRevision` of `api-orders`) in the `appset.yaml` of one environment. `release-*` is a branch, `v*` is a tag; bold marks the change.

| Step | Event | dev | test | prod |
| --- | --- | --- | --- | --- |
| 0 | Initial state | `v0.1.0` | `v0.1.0` | `v0.1.0` |
| 1 | `release-0.2` is cut from `main`; dev → branch | **`release-0.2`** | `v0.1.0` | `v0.1.0` |
| 2 | dev OK → test; `main` keeps growing (0.3) | `release-0.2` | **`release-0.2`** | `v0.1.0` |
| 3 | `release-0.3` is cut; dev → new branch; fixes of 0.2 go to `release-0.2` and reach test automatically | **`release-0.3`** | `release-0.2` | `v0.1.0` |
| 4 | QA of 0.2 OK → tag `v0.2.0`; prod → tag | `release-0.3` | `release-0.2` | **`v0.2.0`** |

Development (`main`) and the three environments move in parallel: at step 3 dev, test, and prod run three different versions.

### 6.2. Files changed per step

Paths are relative to the repository root.

| Step | Branch | File | Change |
| --- | --- | --- | --- |
| 1 | `release-0.2` | `argocd/environments/{dev,test,prod}/backend/api-orders/values.yaml` | `version: 0.1.0` → `0.2.0` in all three files (first commit of the branch) |
| 1 | `main` | `argocd/environments/dev/appset.yaml` | `targetRevision` of `api-orders`: `refs/tags/v0.1.0` → `refs/heads/release-0.2` |
| 2 | `main` | `argocd/environments/test/appset.yaml` | `targetRevision` of `api-orders`: `refs/tags/v0.1.0` → `refs/heads/release-0.2` |
| 3 | `release-0.3` | `argocd/environments/{dev,test,prod}/backend/api-orders/values.yaml` | `version: 0.1.0` → `0.3.0` in all three files (first commit of the branch) |
| 3 | `main` | `argocd/environments/dev/appset.yaml` | `targetRevision` of `api-orders`: `refs/heads/release-0.2` → `refs/heads/release-0.3` |
| 3 | `release-0.2` | `product-charts/backend/api-orders/` or `argocd/environments/test/backend/api-orders/values.yaml` | A fix cherry-picked from `main`; test picks it up automatically |
| 4 | `release-0.2` | none | Tag `v0.2.0` on the commit that test runs |
| 4 | `main` | `argocd/environments/prod/appset.yaml` | `targetRevision` of `api-orders`: `refs/tags/v0.1.0` → `refs/tags/v0.2.0` |

Nothing else changes: `project.yaml`, `bootstrap-environments.yaml`, and the pointers of the other environments and of the other services stay as they are. Releasing all services into one environment edits the four elements of that environment's `appset.yaml` (1 file); releasing one service into every environment edits its element in 3 files.

### 6.3. Rules

- Protect `main` and `release-*` (pull request review, no force-push, no deletion): a push to a followed branch reaches dev and test automatically.
- Before merging, validate with `helm lint --strict` and `helm template` of each chart for each environment with its service `values.yaml` file (commands in `README.md`).
- Fix in `main` first, then cherry-pick into `release-<X.Y>`. After QA sign-off, freeze the branch and tag the commit that test runs.
- A service `version` is set in the first commit of a release branch, in the three environment files of the service (`main` is not bumped); `GET /` of each service shows it. A file left behind keeps its environment on the old version, so keep the three files equal except for intended overrides such as `replicaCount`.
- `targetRevision` is a full ref (`refs/heads/...`, `refs/tags/...`); a branch and a tag never share a name.
- One `targetRevision` per service and environment: moving `api-orders` in `dev` to `release-0.2` does not move `api-users`.
- `bootstrap-environments.yaml`, `project.yaml`, and `appset.yaml` are read from `main` only; copies in `release-*` are ignored.
- The order dev → test → prod is enforced by pull request review, not by Argo CD.

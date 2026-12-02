# Proposal: Argo CD ApplicationSet PoC for Helm Charts from an External Source

**Repository:** `https://github.com/sadoha/argocd-helm-apps-poc.git`
**Branch:** `main` (PoC branch: `poc/group-appsets`)
**Status:** Proposal
**Date:** 2026-12-02

---

## 1. Goal

Deploy services, grouped by team, from versioned Helm charts that live outside the GitOps repository: one `Application` per service and environment, no coupling between them.

- **Minimal:** no HPA, Ingress, CronJob, `templatePatch`, or override layers.
- **Official Argo CD fields and patterns only.**
- **Charts stay external:** the GitOps repository holds only 5-line release descriptors.

---

## 2. Architecture

![Architecture](architecture.svg)

| Level | Folder | What happens |
| --- | --- | --- |
| 1 | `argocd/bootstrap/` | `ApplicationSet` `bootstrap-groups` creates `Application` `bootstrap-<group>` for every folder in `argocd/groups/`. |
| 2 | `argocd/groups/<group>/` | `bootstrap-<group>` installs the `AppProject` (`project.yaml`) and the group `ApplicationSet` `<group>-apps` (`appset.yaml`). |
| 3 | `argocd/groups/<group>/apps/` | `<group>-apps` creates one `Application` per descriptor `<app>/<env>.yaml`. It renders the chart from the external source into namespace `<env>-<group>-app`. |
| Source | `product-charts/` | External source of the Helm charts. In the PoC this folder simulates it; in a real environment it is the products' own repository. |

An `ApplicationSet` template produces only `Application`s (`spec.template` has just `metadata` and `spec`), so it cannot create an `AppProject` or another `ApplicationSet`. The `bootstrap-<group>` `Application`s deliver them.

---

## 3. Repository layout

```text
argocd-helm-apps-poc/
├── README.md
├── .gitignore
├── docs/
│   ├── TECHNICAL_SPECIFICATION.md
│   └── architecture.svg
├── argocd-install/
│   └── values.yaml                     # Argo CD install values (local cluster)
│
├── argocd/                             # === ARGO CD CONTOUR ===
│   ├── bootstrap/                      # Level 1
│   │   └── bootstrap-groups.yaml       # ApplicationSet: bootstrap-groups
│   └── groups/
│       ├── frontend/                   # Level 2 (one folder per group)
│       │   ├── project.yaml            # AppProject: frontend
│       │   ├── appset.yaml             # ApplicationSet: frontend-apps
│       │   └── apps/                   # Level 3 (1 file = 1 Application)
│       │       ├── nginx-portal/{dev,test,prod}.yaml
│       │       └── nginx-docs/{dev,test,prod}.yaml
│       └── backend/                    # Level 2
│           ├── project.yaml            # AppProject: backend
│           ├── appset.yaml             # ApplicationSet: backend-apps
│           └── apps/                   # Level 3
│               ├── api-orders/{dev,test,prod}.yaml
│               └── api-users/{dev,test,prod}.yaml
│
└── product-charts/                     # === EXTERNAL SOURCE (simulated) ===
    ├── frontend/
    │   ├── nginx-portal/
    │   └── nginx-docs/
    └── backend/
        ├── api-orders/
        └── api-users/
```

Each chart has the same structure:

```text
<chart-name>/
├── Chart.yaml
├── values.yaml
├── values.schema.json
├── environments/
│   ├── dev/values.yaml
│   ├── test/values.yaml
│   └── prod/values.yaml
└── templates/
    ├── _helpers.tpl
    ├── configmap.yaml
    ├── secret.yaml                     # frontend charts only
    ├── deployment.yaml
    └── service.yaml
```

---

## 4. Specification

### 4.1. Level 1: `argocd/bootstrap/bootstrap-groups.yaml`

- `ApplicationSet` `bootstrap-groups` in namespace `argocd`; Go templates with `missingkey=error`.
- Generator `git.directories`: `argocd/groups/*` on `main`.
- Template: `Application` `bootstrap-{{.path.basename}}` in project `default`; source is the group folder limited by `directory.include: '{project.yaml,appset.yaml}'`; destination namespace `argocd`.
- `manifest-generate-paths` limits regeneration to `project.yaml` and `appset.yaml`.
- `automated` sync (`prune`, `selfHeal`), `ApplyOutOfSyncOnly=true`, `preserveResourcesOnDeletion: true`.

### 4.2. Level 2: `argocd/groups/<group>/`

- `project.yaml`: `AppProject` `<group>` (sync-wave `-1`). `sourceRepos`: this repository. `destinations`: `https://kubernetes.default.svc`, namespace `*-<group>-app`. `clusterResourceWhitelist`: `Namespace` (needed by `CreateNamespace`).
- `appset.yaml`: `ApplicationSet` `<group>-apps` (sync-wave `0`), generator `git.files` on `argocd/groups/<group>/apps/*/*.yaml`. Template:
  - `Application` `{{.env}}-<group>-{{.app}}` in project `<group>`;
  - source: `repoURL`, `path` (`chartPath`), and `targetRevision` from the descriptor; Helm release name `{{.app}}`; values file `environments/{{.env}}/values.yaml`;
  - destination namespace `{{.env}}-<group>-app`;
  - `automated` sync (`prune`, `selfHeal`), `CreateNamespace=true`, `ApplyOutOfSyncOnly=true`.

### 4.3. Level 3: release descriptor `argocd/groups/<group>/apps/<app>/<env>.yaml`

```yaml
app: nginx-portal
env: dev
repoURL: https://github.com/sadoha/argocd-helm-apps-poc.git
chartPath: product-charts/frontend/nginx-portal
targetRevision: "v0.1.0"
```

| Field | Meaning |
| --- | --- |
| `app`, `env` | Name parts of the `Application` and of the target namespace |
| `repoURL`, `chartPath` | Repository of the chart source and the chart folder in it (`path` is reserved by the Git generator) |
| `targetRevision` | Git tag of the release |

### 4.4. Update isolation

Rule: a change to one release updates exactly one `Application`.

| Change | Reaction | Other Applications |
| --- | --- | --- |
| `targetRevision` bumped in one descriptor | Only that `Application` differs and is synced | Untouched |
| New release tag created | None until a descriptor points to it | Untouched |
| New commit on `main` | None: a tag always resolves to the same commit | Untouched |
| File under `apps/` edited | `bootstrap-<group>` is not refreshed (`directory.include` + `manifest-generate-paths`) | Untouched |
| `project.yaml` or `appset.yaml` edited | Only that group's `bootstrap-<group>` | All 6 `Application`s of the group (by design) |

Rules:

- Use only tags in `targetRevision`; never move or delete a published tag.
- Keep every descriptor valid: one generator reads all descriptors of a group, and the Argo CD documentation does not say how the other `Application`s behave when one file is invalid.
- Keep `RollingSync`, which would couple `Application`s, disabled.

---

## 5. Helm charts

Four charts in `product-charts/`, all on `nginx/nginx-unprivileged` (port `8080`, pinned tag in `values.yaml`):

| Group | Charts | Resources | Purpose |
| --- | --- | --- | --- |
| `frontend` | `nginx-portal`, `nginx-docs` | `ConfigMap`, `Secret`, `Deployment`, `Service` | Basic Auth page on `/`, open `/healthz` |
| `backend` | `api-orders`, `api-users` | `ConfigMap`, `Deployment`, `Service` | JSON with service name, environment, and chart version on `/`, open `/healthz` |

- Environments: `environments/{dev,test,prod}/values.yaml` set `environment` and `replicaCount` (`1`, `1`, `2`); `values.schema.json` validates the input.
- Basic Auth (frontend): `auth_basic` with a user file from a `Secret` built from the static bcrypt value `auth.htpasswd` (demo user `demo` / `poc-demo-password`). `GET /` serves a static file with environment and chart version; `GET /healthz` has `auth_basic off`.
- `Deployment`: `checksum/config` annotation (and `checksum/secret` in the frontend charts), probes on `/healthz`, requests and limits, `revisionHistoryLimit: 1`.
- Hardening: non-root user, read-only root filesystem, no capabilities, `RuntimeDefault` seccomp, no service account token, `emptyDir` on `/tmp`.

---

## 6. Release and promotion

1. Validate: `helm lint --strict` and `helm template` with each `environments/<env>/values.yaml`.
2. Merge to `main` and tag the commit, for example `v0.1.0`.
3. Promote an environment by setting `targetRevision` to the tag in that environment's descriptor only.

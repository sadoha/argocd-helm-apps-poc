# argocd-helm-apps-poc

Argo CD PoC: one Helm chart per service (`product-charts/<group>/<service>`). Each environment in
`argocd/environments/<env>/` has an `ApplicationSet` and, per group, an `AppProject` and one `values.yaml` per service
in `<group>/<service>/` (version and overrides). Bootstrap `ApplicationSet` -> environment `ApplicationSet` -> 1
`Application` per service (12 in total). Sync waves exist only inside the charts (ConfigMap and Secret before Deployment).
Proposal: [docs/TECHNICAL_SPECIFICATION.md](docs/TECHNICAL_SPECIFICATION.md).

![Architecture](docs/architecture.svg)

## Deploy

Prerequisites: a local cluster (kind / minikube / k3d), `helm`, `kubectl`, `git`, a public GitHub repository.
Run all steps in the same shell.

```bash
CTX=<your-kube-context>
kubectl config get-contexts "$CTX"
```

1. Install Argo CD:

   ```bash
   helm repo add argo https://argoproj.github.io/argo-helm
   helm upgrade --install argocd argo/argo-cd --version 10.20.4 \
     --kube-context "$CTX" --namespace argocd --create-namespace -f argocd-install/values.yaml
   ```

2. Merge `poc/group-appsets` into `main` and tag the release the environments point to:

   ```bash
   git fetch origin main && git tag v0.1.0 origin/main && git push origin v0.1.0
   ```

3. Bootstrap (expected: 3 `bootstrap-*` and 12 `<env>-<group>-<service>` `Application`s, all `Synced` / `Healthy`):

   ```bash
   kubectl --context "$CTX" apply -f argocd/bootstrap/bootstrap-environments.yaml
   kubectl --context "$CTX" -n argocd get applications
   ```

4. Smoke test (expected: `401`, `200`, `ok`):

   ```bash
   kubectl --context "$CTX" -n dev-frontend-app port-forward svc/nginx-portal 8081:8080 & PF=$!; sleep 3
   curl -s -o /dev/null -w '%{http_code}\n' localhost:8081/
   curl -s -o /dev/null -w '%{http_code}\n' -u demo:poc-demo-password localhost:8081/
   curl -s localhost:8081/healthz; echo; kill "$PF"
   ```

Argo CD UI: `kubectl --context "$CTX" -n argocd port-forward svc/argocd-server 8080:80`, then open `localhost:8080`.

## Rollback

Deleting an `ApplicationSet` keeps its `Application`s and `Application`s keep the workloads, so the last step removes them.

```bash
kubectl --context "$CTX" -n argocd delete applicationset bootstrap-environments
kubectl --context "$CTX" -n argocd delete application bootstrap-{dev,test,prod}
kubectl --context "$CTX" -n argocd delete applicationset dev-apps test-apps prod-apps
kubectl --context "$CTX" -n argocd delete application {dev,test,prod}-{backend-api-users,backend-api-orders,frontend-nginx-docs,frontend-nginx-portal}
kubectl --context "$CTX" -n argocd delete appproject {dev,test,prod}-{backend,frontend}
kubectl --context "$CTX" delete namespace {dev,test,prod}-{frontend,backend}-app
```

## Notes

- Service input: `argocd/environments/<env>/<group>/<service>/values.yaml` (`version` and overrides of the chart defaults). The chart is `product-charts/<group>/<service>`; `environment` comes from the `ApplicationSet`.
- Promote one service in one environment: set its `targetRevision` in `argocd/environments/<env>/appset.yaml` to a new ref. The chart and the values file are read at that ref. Never move or delete a published tag.
- Sync waves: `-1` on ConfigMap and Secret, `0` on Deployment, set only in the chart templates. They order resources inside one `Application`; services do not wait for each other.
- Basic Auth demo credentials (`nginx-portal`, `nginx-docs`): `demo` / `poc-demo-password`.
- Checks:

  ```bash
  E=dev
  for c in product-charts/*/*/; do
    s=$(basename "$c"); g=$(basename "$(dirname "$c")"); v=argocd/environments/$E/$g/$s/values.yaml
    helm lint --strict "$c" --set environment=$E -f "$v"
    helm template "$s" "$c" --set environment=$E -f "$v" | kubeconform -strict -summary -
  done
  kubeconform -strict -summary -schema-location default \
    -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json' \
    argocd/bootstrap/*.yaml argocd/environments/*/appset.yaml argocd/environments/*/*/project.yaml
  ```

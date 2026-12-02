# argocd-helm-apps-poc

Argo CD PoC: Bootstrap `ApplicationSet` -> group `AppProject` + `ApplicationSet` -> 12 workload `Application`s
that render Helm charts from an external source pinned by Git tag (`product-charts/` simulates it).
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

2. Merge `poc/group-appsets` into `main` and tag the release the descriptors point to:

   ```bash
   git fetch origin main && git tag v0.1.0 origin/main && git push origin v0.1.0
   ```

3. Bootstrap (expected: 2 `bootstrap-*` and 12 workload `Application`s, all `Synced` / `Healthy`):

   ```bash
   kubectl --context "$CTX" apply -f argocd/bootstrap/bootstrap-groups.yaml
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

Workloads stay in the cluster by design, so the last step removes them.

```bash
kubectl --context "$CTX" -n argocd delete applicationset bootstrap-groups
# wait until no bootstrap-* Applications are left, then:
kubectl --context "$CTX" -n argocd delete applicationset frontend-apps backend-apps
# wait until no workload Applications are left, then:
kubectl --context "$CTX" -n argocd delete appproject frontend backend
kubectl --context "$CTX" delete namespace {dev,test,prod}-{frontend,backend}-app
```

## Notes

- Descriptor: `argocd/groups/<group>/apps/<app>/<env>.yaml` (`app`, `env`, `repoURL`, `chartPath`, `targetRevision`).
- Promote one environment: set `targetRevision` to a new tag only in that `<env>.yaml`. Never move or delete a published tag.
- Basic Auth demo credentials (`nginx-portal`, `nginx-docs`): `demo` / `poc-demo-password`.
- Checks: `helm lint --strict product-charts/<group>/<chart>` and
  `helm template <chart> product-charts/<group>/<chart> -f product-charts/<group>/<chart>/environments/<env>/values.yaml | kubeconform -strict -summary -`

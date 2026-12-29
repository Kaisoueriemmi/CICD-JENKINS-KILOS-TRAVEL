# Kubernetes (bonus)

Second deploy target for the same image. The graded path stays Docker
(see `docs/KUBERNETES_RECOMMENDATIONS.md` for the reasoning).

```
base/                  Deployment, Service, ConfigMap (configMapGenerator, hash suffix)
overlays/staging/      namespace kilostravel-staging
overlays/production/   namespace kilostravel-production
```

## Try it locally (kind)

```bash
kind create cluster --name kilostravel
docker pull <user>/kilostravel-backend:<tag>
kind load docker-image <user>/kilostravel-backend:<tag> --name kilostravel
kubectl kustomize k8s/overlays/staging   # review the rendered YAML
cd k8s/overlays/staging && kustomize edit set image kilostravel-backend=<user>/kilostravel-backend:<tag> && cd -
kubectl apply -f k8s/overlays/staging/namespace.yaml
kubectl -n kilostravel-staging create secret generic kilostravel-secret \
  --from-literal=SECRET_KEY="$(openssl rand -hex 32)"
kubectl apply -k k8s/overlays/staging
kubectl -n kilostravel-staging rollout status deployment/kilostravel
kubectl -n kilostravel-staging port-forward svc/kilostravel 8081:8000
curl localhost:8081/health
```

The `SECRET_KEY` secret is created outside Git, never put it in `k8s/`.
`kustomize edit` needs the standalone `kustomize` binary (kubectl only has `kustomize` build).
`replicas: 1` while the database is SQLite.

## In the Jenkins pipeline

- Stage **Validate manifests** (every run, also pull requests): kustomize renders both
  overlays, `kubeconform -strict` checks them. Same check in GitHub Actions.
- Build with parameter `DEPLOY_TARGET=k8s` (default `docker`, the graded path): the
  Docker deploy stages are skipped and **Deploy to staging/production (Kubernetes)** run:
  the image tag is added to a copy of the overlay in `build/`, `kubectl apply -k`,
  `rollout status`, the same two smoke checks as F9 through `kubectl port-forward`.
  On failure: `kubectl rollout undo`, then the run fails.
- Needed once, in Jenkins (Manage Jenkins > Credentials):
  - `kubeconfig`: *Secret file*, a kubeconfig limited to the two namespaces
  - `kilostravel-secret-key`: *Secret text*, the app `SECRET_KEY` (becomes the Kubernetes Secret)
- Agents need `kubectl`: rebuild the agent image (`jenkins/Dockerfile.agent`).
- The cluster must be able to pull `<DOCKERHUB_USER>/kilostravel-backend:<tag>`
  (public repository, or an `imagePullSecret`; with `kind`, `kind load docker-image`).

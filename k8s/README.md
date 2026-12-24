# Kubernetes (bonus)

Second deploy target for the same image. The graded path stays Docker
(see `docs/KUBERNETES_RECOMMENDATIONS.md` for the reasoning).

```
base/                  Deployment, Service, ConfigMap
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

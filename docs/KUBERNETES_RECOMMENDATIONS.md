# Kubernetes: recommended addition

A proposal, not delivered. It is a **bonus**: the graded path stays Jenkins and
Docker (staging on 8081, production on 8082). Kubernetes would be a second
deploy target for the same image, added only if the team has time after the
required features and the other bonuses.

## What the app needs (from the repo today)

| Fact | Where | Consequence for Kubernetes |
|---|---|---|
| Image `nesrinebousrih/kilostravel-backend:<version>.<build>`, never `latest` | README, F7 | Pin the exact tag in the manifest; the pipeline sets it |
| Listens on port 8000, runs as `appuser` (uid 1000), working dir `/app` | `backend/Dockerfile` | `containerPort: 8000`, `runAsUser: 1000` |
| Only `GET /health` exists (answers `{"status":"healthy","environment":"..."}`) | `backend/app/main.py`, F9 | Use it for startup, liveness and readiness. A separate `/ready` would need new code |
| Config by environment: `ENVIRONMENT`, `DATABASE_URL`, `REDIS_URL`, `SECRET_KEY` | `backend/app/core/config.py` | ConfigMap for the first three, Secret for `SECRET_KEY` |
| `SECRET_KEY` has an insecure default in the code | `config.py` | The Secret is mandatory, never rely on the default |
| `DATABASE_URL` defaults to a SQLite file in the container | `config.py` | With SQLite, **one replica only**: each pod would have its own database |
| One uvicorn worker, because `create_all()` races at start-up | `Dockerfile` | Keep `WEB_CONCURRENCY=1`; with several replicas on PostgreSQL, create the tables in a Job before the rollout |
| App writes its SQLite file under `/app` | `Dockerfile` | `readOnlyRootFilesystem: true` only after the database moves to PostgreSQL |

## Mapping from today's pipeline

| Today (Docker) | Kubernetes |
|---|---|
| `docker run -p 8081:8000` container `kilostravel-staging` | `Deployment` + `Service` in namespace `kilostravel-staging` |
| Port 8082, container `kilostravel-production` | Same objects in namespace `kilostravel-production` |
| `-e ENVIRONMENT=...`, `DEBUG=false` | `ConfigMap` per namespace |
| Smoke test with `docker exec ... curl` | `kubectl rollout status` then `curl` through `kubectl port-forward` or a test `Pod` |
| Restore the `-previous` container when the smoke test fails | `kubectl rollout undo deployment/kilostravel` |
| Rollback job (`Jenkinsfile.rollback`, older tag) | `kubectl set image` to the older tag, or `rollout undo --to-revision` |
| Approval before production (F10) | Unchanged: same `input` step, then apply to the production namespace |

## Proposed layout

```
k8s/
  base/                  Deployment, Service, ConfigMap, kustomization.yaml
  overlays/staging/      namespace, replicas, ENVIRONMENT=staging
  overlays/production/   namespace, replicas, ENVIRONMENT=production, PDB
```

Kustomize (built into `kubectl`) is enough: no Helm to learn for one service.

Choices for the `Deployment`:

- `replicas: 1` while the database is SQLite; `2` in production once it is PostgreSQL.
- `RollingUpdate` with `maxUnavailable: 0`, so a bad tag never removes the working pod.
- Probes on `/health` port 8000: `startupProbe` (the first start creates the tables),
  then `livenessProbe` and `readinessProbe`.
- `resources` requests and limits on the container (start from 100m CPU / 256Mi
  memory requests, measure, then adjust).
- Pod security: `runAsNonRoot`, `runAsUser: 1000`, `allowPrivilegeEscalation: false`,
  `capabilities.drop: [ALL]`; `automountServiceAccountToken: false` (the app never
  calls the Kubernetes API).
- `SECRET_KEY` from a `Secret` created outside Git (`kubectl create secret ...`
  from a Jenkins credential). No secret value in `k8s/`.
- Image tag set by the pipeline with `kustomize edit set image`, never edited by hand.

## Pipeline changes (Jenkinsfile)

1. Stage **Validate manifests**: `kubectl kustomize k8s/overlays/<env>` piped to
   `kubeconform -strict`. Runs on pull requests too, with no cluster needed.
2. Stage **Deploy to Kubernetes** (replaces `docker run` when the target is `k8s`):
   `kustomize edit set image`, `kubectl apply -k`, `kubectl rollout status --timeout=120s`.
3. Smoke test: same two checks as F9 (`/health` and the baggage credit), through
   `kubectl port-forward`.
4. On failure: `kubectl rollout undo`, then fail the run, as the Docker restore does.
5. A `DEPLOY_TARGET` parameter (`docker` default, `k8s`) so the graded Docker path
   keeps working while Kubernetes is tried.

The kubeconfig is a Jenkins file credential on the agent; use a ServiceAccount
limited to the two namespaces, not cluster-admin.

## Where to run it

- **Local, free:** `kind` or minikube on `agent-kais` (one node). Enough for the demo.
- A shared cloud cluster is not needed and would add cost and secrets to manage.

## Steps and order

| # | Step | Effort | Priority |
|---|---|---|---|
| 1 | `k8s/base` + overlays, applied by hand on a local `kind` cluster | M | P1 |
| 2 | Manifest validation (`kubeconform`) in the pipeline and on pull requests | S | P1 |
| 3 | `DEPLOY_TARGET=k8s` deploy stage with rollout status and `rollout undo` | M | P1 |
| 4 | Rollback job: `kubectl set image` to an older tag | S | P2 |
| 5 | Move the database to PostgreSQL (`ci/` already tests with it), a `Job` for the tables, `replicas: 2` and a PodDisruptionBudget | L | P2 |
| 6 | `readOnlyRootFilesystem`, `NetworkPolicy`, Prometheus scraping through the existing monitoring | M | P3 |

Effort: S under 1 hour, M a few hours, L a day.

## Risks

- **Scope:** the graded features come first. Stop after step 3 if time is short; the
  Docker path is unchanged.
- **Docker socket on the agent:** `kind` runs inside Docker, so it works with the
  existing agent set-up, but the cluster lives only while that PC is on.
- **SQLite:** a restart of the pod loses the data unless a volume is added; acceptable
  for staging and the demo, not for real users.

# Kubernetes (bonus)

Second deploy target for the same image. The graded path stays Docker
(see `docs/KUBERNETES_RECOMMENDATIONS.md` for the reasoning).

```
rbac/                  ServiceAccount + Roles for Jenkins (applied once by an admin)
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
  - `kubeconfig`: *Secret file*, the kubeconfig of the `jenkins` ServiceAccount
    (limited to the two namespaces, see **RBAC for Jenkins** below), never an admin one
  - `kilostravel-secret-key`: *Secret text*, the app `SECRET_KEY` (becomes the Kubernetes Secret)
- Agents need `kubectl`: rebuild the agent image (`jenkins/Dockerfile.agent`).
- The cluster must be able to pull `<DOCKERHUB_USER>/kilostravel-backend:<tag>`
  (public repository, or an `imagePullSecret`; with `kind`, `kind load docker-image`).

## RBAC for Jenkins (least privilege)

Jenkins never gets an admin kubeconfig. `rbac/jenkins-deployer.yaml` answers the
three questions of chapter 8:

| | Object | Value |
|---|---|---|
| WHO | ServiceAccount | `jenkins` in namespace `kilostravel-ci` |
| WHAT | Role `kilostravel-deployer` | the verbs the deploy stages use, no `delete` |
| WHERE | RoleBinding | `kilostravel-staging` and `kilostravel-production` only |

The Role is wider than the slide's "get/patch deployments" because the pipeline also
applies the Service and the ConfigMap, writes the app Secret, waits on the ReplicaSets
(`rollout status`/`undo`), smoke-tests through `port-forward` and reads logs and events
on failure. Two limits matter:

- **Secrets:** Jenkins may read and patch only `kilostravel-secret`. It cannot list
  Secrets or read any other one. `create` stays open because RBAC cannot restrict
  `create` by name.
- **Namespaces** are cluster-wide objects, so a Role cannot cover them. A small
  ClusterRole allows `get`/`patch` on the two namespaces, by name. The admin creates them.

One-time setup (cluster admin):

```bash
kubectl apply -f k8s/rbac/jenkins-deployer.yaml
TOKEN=$(kubectl -n kilostravel-ci get secret jenkins-token -o jsonpath='{.data.token}' | base64 -d)
kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' > ca.b64
SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
# jenkins.kubeconfig: cluster = $SERVER + ca.b64, user = token $TOKEN
# -> upload it as the "kubeconfig" Secret file credential, then delete the local copy
kubectl auth can-i delete deployments -n kilostravel-production \
    --as=system:serviceaccount:kilostravel-ci:jenkins      # no
```

Revoke Jenkins: `kubectl -n kilostravel-ci delete secret jenkins-token`.

Proof on kind (`docs/evidence/k8s-rbac/`): a full deploy, a bad tag rolled back by
`rollout undo`, all with the ServiceAccount token, and `kubectl auth can-i` answering
`no` to delete, other namespaces, other Secrets and cluster-wide changes.

## Rollout history

`revisionHistoryLimit: 5` keeps five old ReplicaSets for `rollout undo`. After each
`apply`, the pipeline sets `kubernetes.io/change-cause`, so the history shows which
build put which tag:

```
$ kubectl -n kilostravel-staging rollout history deployment/kilostravel
REVISION  CHANGE-CAUSE
2         Jenkins kilostravel-pipeline #102: image 1.0.25-bad
3         Jenkins kilostravel-pipeline #101: image 1.0.25
```

Revision 1 came back as revision 3 after the undo: the highest number is the version
running now.

## Blue-green in production (opt-in)

Build with `DEPLOY_ENV=production`, `DEPLOY_TARGET=k8s`, `K8S_STRATEGY=blue-green`.
Staging always uses the rolling update.

```
overlays/production-blue-green/   one Deployment kilostravel-COLOR (COLOR = blue or green),
                                  no Service (its selector is the switch)
```

| Step | What the pipeline does (`deployBlueGreen()`) | If it fails |
|---|---|---|
| 1 | Reads the live color from the Service selector, picks the other one (idle) | |
| 2 | Applies the image on `kilostravel-<idle>`, `rollout status` | red, no switch, the idle color is undone: users stay on the live color |
| 3 | Smoke test on the idle color (port-forward to its Deployment) | same |
| 4 | `input`: "Send production users to <idle>?" | Abort: no switch, the idle color stays for a look |
| 5 | `kubectl patch service kilostravel` to `color: <idle>`, smoke test through the Service | switched back to the old color |
| 6 | The old color keeps running until the next release | |

Rollback by hand, in seconds:

```bash
kubectl -n kilostravel-production patch service kilostravel \
  -p '{"spec":{"selector":{"app":"kilostravel","color":"blue"}}}'
```

**First blue-green run** (the Service selector is only `app=kilostravel`): blue pods
would match it and get users before the approval. So the pipeline first gives the
rolling Deployment `kilostravel` the color `legacy` (its pod rolls once, same version)
and points the Service at `color: legacy`. Users stay on the version they have; blue
gets none until the switch.

**Back to rolling?** Once the selector has a color, a run with `K8S_STRATEGY=rolling`
stops with "production is on blue-green": a rolling update would change a Deployment
that gets no traffic, and its smoke test would pass on the colored pods. To go back,
an admin removes the color from the selector.

Each color has its own SQLite file: data written after a switch is not in the other color.

Proof (`docs/evidence/k8s-blue-green/`, summary in `00-sequence.txt`): the functions
copied unchanged from the Jenkinsfile, run on a test Jenkins against kind with the
`jenkins` ServiceAccount. Rolling deploy, then the first blue-green run with the
approval refused (the endpoints during the wait show only the legacy pod), approved
(users on blue), next release on green, a tag that does not exist (no switch, blue
undone), a rolling run while on blue-green (refused). Not tested: a version that
passes step 3 but fails step 5 (switch back).

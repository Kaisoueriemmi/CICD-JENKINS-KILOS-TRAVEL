# ✈️ KilosTravel: CI/CD with Jenkins and Docker

<!-- Pipeline badge: added with F1/F2 once Jenkins is reachable (Embeddable Build Status plugin) -->
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

## Scenario

Travelers often pay for baggage allowance they don't use, then pay overage fees
on their next trip. **KilosTravel** turns the unused kilos into credit in a
wallet that they can spend on later flights. The app moves credit that has real
value, so a broken release can show wrong balances or lose credit. Every change
must be built, tested and deployed through the same automated pipeline:
staging first, then production after a manual approval.

## What the pipeline ships

The **backend API** (FastAPI, Python 3.11) with four features: auth, baggage
credit calculation, wallet, and IATA airport lookup. Details, test layout and
stages are in [docs/CICD_SCOPE.md](docs/CICD_SCOPE.md).

```
backend/            FastAPI app, unit + HTTP tests, Dockerfile
ci/                 HTTP test script, app + PostgreSQL compose file for the pipeline
jenkins/            shared Jenkins (Docker, config as code) + Mailpit
Jenkinsfile         the pipeline, read by Jenkins from this repo (Pipeline script from SCM)
frontend/           Next.js UI (not part of the pipeline)
```

## Run the app

**With Docker (backend only).** This is the image the pipeline builds: the
`production` stage of `backend/Dockerfile` (Python 3.11, non-root user, port 8000,
`HEALTHCHECK` on `/health`). It uses SQLite inside the container, so it needs no
database or API keys. From the repository root:

```bash
# 1. Build the image (about 5 minutes the first time)
docker build --target production -t kilostravel-backend:local backend/

# 2. Run it on port 8000
docker run -d -p 8000:8000 --name kt-local kilostravel-backend:local

# 3. Wait about 30 seconds (first health check), then check it
docker ps --filter name=kt-local        # STATUS: Up ... (healthy)
curl http://localhost:8000/health

# 4. Stop and remove it
docker rm -f kt-local
```

- On Windows PowerShell, write `curl.exe` instead of `curl`, and use
  `Start-Sleep -Seconds 30` to wait.
- `Empty reply from server` right after `docker run` means the app is still
  starting: wait until `docker ps` shows `(healthy)`.
- One uvicorn worker by default. More workers: `docker run -e WEB_CONCURRENCY=4 ...`
  (with SQLite, several workers can race when they create the tables at start-up).

**Published image (no build needed):**

```bash
docker run -d -p 8000:8000 nesrinebousrih/kilostravel-backend:<tag>
```

**Without Docker:**

```bash
cd backend
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload          # http://localhost:8000/docs
```

**Full stack (PostgreSQL, Redis, backend, frontend):** `docker compose up -d`

**Tests:**

```bash
cd backend
RATE_LIMIT_ENABLED=false pytest -m unit
RATE_LIMIT_ENABLED=false pytest -m http
```

## Addresses

| Environment | URL | Deployed by | Status |
|---|---|---|---|
| Local | http://localhost:8000 | `docker run` / `uvicorn` | done |
| Staging | http://HOST:8081 | pipeline stage F9, automatic | done |
| Production | http://HOST:8082 | pipeline stage F10, after manual approval | done |
| Jenkins | http://HOST:8080 | [jenkins/README.md](jenkins/README.md) | done |
| Mailpit | http://HOST:8025 | pipeline e-mails (F11) | done |

`HOST` is the machine running the shared Jenkins. "planned" rows are not
delivered yet; the status changes to "done" when their pull request is merged.

| Check | Request | Expected answer |
|---|---|---|
| Health | `GET /health` | `200`, `"status": "healthy"` |
| Baggage credit | `GET /api/v1/baggage/credit?flight_type=international&allowed_kg=23&actual_kg=18` | `200`, `{"flight_type":"international","unused_kg":5.0,"credit_kg":7.5}` |

The F9 stage runs both checks after each deployment, inside the container
(`docker exec ... curl`), and compares the body **exactly**: `/health` must be
`{"status":"healthy","environment":"staging"}` (or `"production"`), the baggage
credit must be the JSON above. Any other answer makes the run red and stops it.
Staging and production run on the agent labelled `deploy` (agent-kais), from
the image pulled from Docker Hub, as containers `kilostravel-staging` and
`kilostravel-production`.

**Production (F10).** Run *Build with Parameters* with `DEPLOY_ENV=production`.
After staging passes its smoke test, Jenkins asks *Deploy ... to production
(port 8082)?* (Blue Ocean, or the paused stage in the classic view). Only
`kais`, `nesrine`, `amine` (or an admin) can answer. *Deploy to production*
deploys the same tag on 8082 and smoke-tests it; *Abort*, or no answer within
15 minutes, deploys nothing (run ABORTED, production unchanged). The 15 minutes
cover only the wait (stage *Approve production*), not the deployment. If the
smoke test fails, the previous production container is started again.

## Docker Hub

Image: [`nesrinebousrih/kilostravel-backend`](https://hub.docker.com/r/nesrinebousrih/kilostravel-backend),
tagged `<version>.<build number>` (for example `1.0.10` = version 1.0, Jenkins build #10).

The pipeline builds the image only when the build is green (F7), scans it with
Trivy, then pushes it with the `dockerhub-creds` Jenkins credential (F8).
The account comes from `DOCKERHUB_USER` in `jenkins/.env`.
Proof: [screenshots/06-dockerhub-tags.png](screenshots/06-dockerhub-tags.png).

## Pipeline

| Stage | Feature | Owner | Status |
|---|---|---|---|
| Checkout from Git (Pipeline script from SCM) | F1 | Kais | done |
| Build: venv + `pip install`, versioned archive | F2 | Kais | done |
| Unit tests // HTTP tests (parallel) | F3 | Kais | done |
| JUnit reports | F4 | Kais | done |
| Parameters `DEPLOY_ENV` + `APP_VERSION` | F5 | Amine | done |
| Archive artifacts + reports, fingerprinted | F6 | Kais | done |
| Docker image, only if green, tag `version.build` | F7 | Nesrine | done |
| Push to Docker Hub with credentials | F8 | Nesrine | done |
| Deploy to staging (8081) + smoke test | F9 | Amine | done |
| Production (8082) after approval | F10 | Amine | done |
| E-mail on success and failure (Mailpit) | F11 | Nesrine | done |
| Clean workspace (`cleanWs()`) | F12 | Kais | done |

### Parameters (F5)

*Build with Parameters* in Jenkins shows two parameters. Automatic runs
(pollSCM, nightly cron) use the defaults, so they never deploy to production.

| Parameter | Values | Default | Used for |
|---|---|---|---|
| `DEPLOY_ENV` | `staging`, `production` | `staging` | `staging`: deploy on 8081 only. `production`: staging first, then 8082 after approval (F10) |
| `APP_VERSION` | `major.minor`, e.g. `1.1` | `1.0` | image tag `<APP_VERSION>.<build number>`; any other format stops the run at Checkout |

The first run after the Jenkinsfile change only registers the parameters;
*Build with Parameters* appears from the next run.

| Bonus | Owner | Status |
|---|---|---|
| HTTP tests against app + PostgreSQL containers | Kais | done |
| Coverage, build yellow under 70 % | Kais | done |
| pollSCM + nightly cron | Kais | done |
| Timeouts and `retry(3)` | Kais | done |
| Dockerfile `HEALTHCHECK` | Nesrine | done |
| flake8 code quality stage | Nesrine | done |
| Trivy scan, CRITICAL stops the pipeline | Nesrine | done |
| GitHub Actions workflow vs Jenkinsfile | Nesrine | done |
| Rollback job to redeploy an older tag | Amine | done (PR #31) |
| Multibranch pipeline + pull request builds | Amine | done (PR #31) |
| Slack notification | Amine | done (PR #31) |
| Secret scan (gitleaks) + dependency audit (pip-audit) | Nesrine | done (PR #29) |
| Kubernetes: Kustomize overlays, manifest validation, `DEPLOY_TARGET=k8s` with `rollout undo` ([k8s/README.md](k8s/README.md)) | Kais | done (PR #34, #35); commands run by hand on a local kind cluster (PR #41), not yet from Jenkins |

### Rollback, multibranch and Slack

- **Rollback.** Jenkins job `kilostravel-rollback` (`Jenkinsfile.rollback`).
  *Build with Parameters*: `TARGET_ENV` (`production` or `staging`) and
  `ROLLBACK_TAG` (an existing tag such as `1.0.12`, see Docker Hub). Production
  asks for the same approval as F10. It uses the same smoke test and restores the
  running container if the old tag fails.
- **Multibranch.** Job `kilostravel-multibranch` scans GitHub every 5 minutes and
  builds `main` and every pull request (`PR-<n>`), up to the tests and scans.
  It never pushes or deploys. Only `kilostravel-pipeline` pushes to Docker Hub
  and deploys, so image tags stay unique (each job counts its own builds).
- **Slack.** Set `SLACK_WEBHOOK_URL` in `jenkins/.env` (Slack incoming webhook).
  Each run posts its result next to the e-mail. Empty value: skipped. A Slack
  error never fails the build.

## Team and work split

| Member | GitHub | CI/CD work |
|---|---|---|
| Kais Oueriemmi | [@Kaisoueriemmi](https://github.com/Kaisoueriemmi) | F1–F4, F6, F12, shared Jenkins, app scope + tests, Kubernetes bonus |
| Nesrine Bousrih | [@NesrineBousrih](https://github.com/NesrineBousrih) | F7, F8, F11, Dockerfile, report |
| Mohamed Amine Bougueddima | [@mohamedamine596](https://github.com/mohamedamine596) | Git workflow, README, F5, F9, F10 (done); rollback, multibranch, Slack (done); demo script: [docs/DEMO.md](docs/DEMO.md) |

Each member commits in the app, the tests or the Jenkinsfile through their own
features (see the Status columns above for what is merged today).
Workflow (branches, commits, pull requests, reviews): [CONTRIBUTING.md](CONTRIBUTING.md).
Planning: Trello board `CID-JENKINS-PROJECT`.

## Sources and licences

| What | Source | Licence |
|---|---|---|
| KilosTravel application (base code) | Kais Oueriemmi, this repo's initial commit | MIT ([LICENSE](LICENSE)) |
| Frameworks and libraries | FastAPI, SQLAlchemy, Pydantic, pytest, Next.js (see `backend/requirements.txt`, `frontend/package.json`) | their own open-source licences |
| Jenkins image | [jenkins/jenkins](https://hub.docker.com/r/jenkins/jenkins) | MIT |
| Image scanner | [aquasec/trivy](https://github.com/aquasecurity/trivy) | Apache 2.0 |
| Mail catcher | [axllent/mailpit](https://github.com/axllent/mailpit) | MIT |

The tests, the Dockerfiles, the Jenkinsfile, `.github/workflows/`, `ci/` and
`jenkins/` are our own work.

## More docs

- [docs/CICD_SCOPE.md](docs/CICD_SCOPE.md): features in scope, tests, pipeline stages
- [jenkins/README.md](jenkins/README.md): start, check and back up the shared Jenkins
- [screenshots/README.md](screenshots/README.md): proof of each pipeline result
- [docs/GITHUB_ACTIONS_VS_JENKINS.md](docs/GITHUB_ACTIONS_VS_JENKINS.md): the GitHub Actions workflow compared with the Jenkinsfile
- [docs/KUBERNETES_RECOMMENDATIONS.md](docs/KUBERNETES_RECOMMENDATIONS.md): Kubernetes bonus: reasoning and steps (how to run it: [k8s/README.md](k8s/README.md))
- [docs/API.md](docs/API.md): API reference
- [START_HERE.md](START_HERE.md): original app guide (frontend + backend)

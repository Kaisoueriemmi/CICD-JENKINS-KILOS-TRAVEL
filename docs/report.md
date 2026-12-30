# KilosTravel CI/CD pipeline: project report

Team: Kais Oueriemmi, Mohamed Amine Bougueddima, Nesrine Bousrih.
Repository: https://github.com/Kaisoueriemmi/CICD-JENKINS-KILOS-TRAVEL

> Working draft, exported to `report.pdf` (3 to 5 pages) at the end.
> Each member writes their own stages; every section lands through a reviewed pull request.
> `TODO (name)` marks a part that member still has to write.

## 1. The project in short

KilosTravel is a FastAPI (Python 3.11) backend that turns unused baggage allowance into
credit. We built a Jenkins pipeline that takes every commit from GitHub to a tested,
scanned and versioned Docker image on Docker Hub and tells the team by e-mail. The
deployment to staging and production is planned (F9, F10, in progress).

| Tool | Role in the project |
|---|---|
| GitHub | Code, one branch and one pull request per change, `main` protected (1 approval) |
| Jenkins LTS (JDK 21) in Docker | The pipeline, shared by the team (configuration as code in `jenkins/`) |
| Docker / Docker Hub | The app image, versioned `1.0.<build number>` |
| Mailpit | Catches the pipeline e-mails, nothing leaves the CI network |
| Trivy | Scans the image for known vulnerabilities before the push |
| GitHub Actions | Runs build + tests on every push and pull request |
| Trello | Scrum board: backlog, sprints, Definition of Done |

## 2. The pipeline at a glance

![Run #16 in Blue Ocean: all stages green](../screenshots/01b-blueocean-run-16-full-pipeline.png)

Run #16 (started by the nightly trigger): every stage is green, from Checkout to the push
to Docker Hub, with Code quality, the parallel tests, PostgreSQL, Coverage and the Trivy scan.

| # | Stage | Feature | What it does | Why | Author |
|---|---|---|---|---|---|
| 1 | Checkout | F1 | Gets the code, Dockerfile and Jenkinsfile from Git | One source of truth | Kais |
| 2 | Build | F2 | Creates the virtualenv, installs dependencies, compiles, archives the app | Fails fast on a broken install | Kais |
| 3 | Secrets and dependencies | bonus | gitleaks scans the Git history for secrets; pip-audit checks the installed packages for known vulnerabilities | A leaked token or a vulnerable library is caught before anything is packaged | Nesrine |
| 4 | Code quality | bonus | flake8 on the backend | Style problems and unused code caught early | Nesrine |
| 5 | Tests: unit // HTTP | F3, F4 | Two test stages in parallel, JUnit reports | Fast feedback, real HTTP checks | Kais |
| 6 | HTTP tests vs PostgreSQL | bonus | The app and PostgreSQL in containers, HTTP tests against them | Same database type as production | Kais |
| 7 | Coverage | bonus | Merges coverage, yellow under 70 % | Untested code is visible | Kais |
| 8 | Docker image | F7 | Builds the image only if everything is green | Never package failing code | Nesrine |
| 9 | Security scan (Trivy) | bonus | Scans the image, a fixable CRITICAL stops the build | Never publish a known critical hole | Nesrine |
| 10 | Push to Docker Hub | F8 | Pushes the versioned image with a stored token | Staging and production pull the same image | Nesrine |
| 11 | Deploy to staging (planned) | F9 | Runs the image on port 8081 + smoke test | `TODO (Amine)` | Amine |
| 12 | Deploy to production (planned) | F10 | Manual approval, then port 8082 | `TODO (Amine)` | Amine |
| post | E-mail, archive, clean | F11, F6, F12 | E-mail on every outcome, artifacts with fingerprints, clean workspace | The team knows the result without watching Jenkins | Nesrine, Kais |

## 3. Stages in detail

### 3.1 Continuous integration (F1 to F4, F6, F12)

**F1, checkout.** The job `kilostravel-pipeline` is a "Pipeline script from SCM": Jenkins
reads the `Jenkinsfile` from GitHub, so the pipeline is versioned with the code.

**F2, build.** In a `python:3.11-slim` container, the stage creates a virtual environment,
installs `backend/requirements.txt`, compiles the app (`compileall`) and packs the source
as `build/dist/kilostravel-backend-<build>.tar.gz`.

**F3, parallel tests.** Unit tests (`pytest -m unit`) and HTTP tests (`ci/run_http_tests.sh`)
run side by side. A failing test (pytest exit code 1) marks the build UNSTABLE (yellow);
tests that cannot run at all stop it (red). Either way the Docker stages are skipped:
they only run when `currentBuild.currentResult == 'SUCCESS'`.

**F4, JUnit reports.** Each test stage writes a JUnit XML file in `build/test-results/`;
`junit` in `post { always }` shows them on the build's Test Result page.

**F6, archived artifacts.** `archiveArtifacts` keeps the source archive, the test reports,
the coverage report and the `build/*.log` files, with `fingerprint: true`.

**F12, clean workspace.** `cleanWs()` in `post { cleanup }` (see 3.2).

### 3.2 Image, push and e-mail (F7, F8, F11)

**F7, Docker image.** The stage runs only when the build is still green
(`when { currentBuild.currentResult == 'SUCCESS' }`): a failed or yellow test run never
produces an image. It builds the `production` stage of `backend/Dockerfile` (Python
3.11.18 on Debian 13, non-root user, `HEALTHCHECK` on `/health`) and tags it
`$IMAGE_REPO:1.0.<build number>`, never `latest`, so every image points to one build.
`IMAGE_REPO` comes from `DOCKERHUB_USER` in the Jenkins configuration, so the image name
always matches the account of the stored token.

**F8, push to Docker Hub.** The Read & Write token is a Jenkins credential
(`dockerhub-creds`), used inside `withCredentials`. The shell reads it from an
environment variable (`docker login --password-stdin`): it is never in Git, never on the
command line, and masked in the log. The push is wrapped in `retry(3)` and a 10-minute
`timeout`, and `docker logout` runs in `post { always }`. Proof: tag `1.0.10` on Docker
Hub (screenshot 06).

**F11, e-mail.** `post { success / unstable / failure / aborted }` calls one helper,
`notifyTeam(status)`, which sends an HTML e-mail with `emailext` to the team: subject
`[KilosTravel] <RESULT> - version 1.0.<build> (build #<n>)`, then the job, branch,
commit and links to the build and its test report. Mailpit catches it. `cleanWs()` moved
to `post { cleanup }`, which runs last, after the e-mails. Proof: screenshot 11.

### 3.3 Continuous delivery (F5, F9, F10)

`TODO (Amine)`: pipeline parameters, staging on port 8081 with the smoke test
(`/health` and `/api/v1/baggage/credit`), production on port 8082 after manual approval.

## 4. Bonus features: the problem each one solves

| Bonus | Problem it solves | How | Proof | Author |
|---|---|---|---|---|
| Code quality (flake8) | Unused imports and messy code reach `main` unseen | Own stage, rules in `backend/.flake8`; any finding makes the build yellow, so no image | 479 findings with our `backend/.flake8` (539 without exclusions) fixed to 0 before the stage was added; report `build/flake8.log` | Nesrine |
| Trivy security scan | An image with a known vulnerability could be published | `aquasec/trivy:0.76.2` (pinned) between image and push; a fixable CRITICAL fails the build; HIGH listed and counted, not blocking | Run #11: 0 CRITICAL, 14 HIGH. Run #12: 1 HIGH | Nesrine |
| Secret scan + dependency audit (gitleaks, pip-audit) | A token committed by mistake stays in the Git history; a vulnerable Python package reaches the image unseen | Stage right after the build, two checks in parallel. gitleaks (`v8.30.0`, pinned) reads the whole history: a new secret makes the build red. pip-audit (`2.10.1`) checks the exact installed packages: a known vulnerability makes the build yellow, so no image | First scan: 4 gitleaks findings, all doc examples (placeholders, public JWT header), listed in `.gitleaksignore`. pip-audit: 4 advisories; python-dotenv 1.0.0 -> 1.2.2 and pytest 7.4.4 -> 9.0.3 fixed (42 tests pass), the 2 with no fix do not apply to our code and are accepted by id | Nesrine |
| GitHub Actions vs Jenkinsfile | No check on a pull request when the Jenkins host is off | `.github/workflows/ci.yml`: build, then unit and HTTP tests in parallel, on every push and PR | A green or red check on every pull request since #10 was merged; comparison in `docs/GITHUB_ACTIONS_VS_JENKINS.md` | Nesrine |
| Dockerfile HEALTHCHECK | Docker cannot tell a running but broken container | `HEALTHCHECK` on `/health` every 30 s in the production stage; `docker ps` shows `(healthy)` | `docker ps` shows `(healthy)`; the smoke test of staging and production (`deployAndSmokeTest`, F9/F10) waits for `/health` and checks its answer before the deployment counts as done | Nesrine (check), Amine (smoke test) |
| App + PostgreSQL in containers | The plain HTTP tests use SQLite, which can hide PostgreSQL-only problems | `ci/docker-compose.ci.yml`: `postgres:15-alpine`, the app image and a test container on one private network; HTTP tests run against them, then `down -v` | Stage `HTTP tests vs PostgreSQL`; report `build/test-results/db.xml` | Kais |
| Coverage, yellow under 70 % | Untested code goes unnoticed | `Coverage` stage merges the coverage files, writes XML and HTML, `coverage report --fail-under=70` turns the build yellow (`COVERAGE_MIN`) | Screenshot 05: 77 % against a 70 % threshold | Kais |
| Automatic triggers | Nobody has to click "Build Now" | `pollSCM('H/5 * * * *')` plus a nightly `cron('H 2 * * *')` | The merge of #15 started run #12 by itself | Kais |
| Timeouts and retries | A stuck build blocks the only Jenkins; a network blip fails a push | `timeout(30 MINUTES)` on the whole pipeline, `timeout(10 MINUTES)` and `retry(3)` on the Docker Hub push, `timeout(15 MINUTES)` on the Trivy scan | In `Jenkinsfile` (`options`, push and scan stages) | Kais |
| Kubernetes target (rolling update + rollback) | A bad version on one Docker host takes production down; going back means a rebuild | `DEPLOY_TARGET=k8s`: Kustomize overlays per namespace, readiness/liveness/startup probes, `maxUnavailable: 0`, `rollout status` then `rollout undo` on failure, `revisionHistoryLimit: 5` and a `change-cause` per build | `docs/evidence/k8s-kind/`: bad tag rolled back, the old pod served the whole time | Kais |
| Least-privilege RBAC for Jenkins | A stolen Jenkins kubeconfig could delete anything or read every Secret | `k8s/rbac/`: ServiceAccount `jenkins`, a Role in the two namespaces with only the verbs the deploy uses (no `delete`), only the one app Secret | `docs/evidence/k8s-rbac/`: full deploy and rollback with the token; `kubectl auth can-i` says `no` to delete, other namespaces, other Secrets | Kais |
| Blue-green production (opt-in) | A rolling update still sends users to the new version before anyone has looked at it | `K8S_STRATEGY=blue-green`: new version on the idle color, smoke test on it, approval, then the Service selector moves (`kubectl patch service`); a failed check switches back | `docs/evidence/k8s-blue-green/`: blue, then green, bad tag (no switch), approval refused (no switch) | Kais |
| Shared Jenkins as code | A hand-configured Jenkins cannot be rebuilt or shared | `jenkins/`: Dockerfile (LTS JDK 21 + Docker client and Compose plugin), `plugins.txt`, `casc.yaml` (users, credentials, Mailpit, the job), reached by the team through Tailscale | Config reviewed in pull requests, in `jenkins/` | Kais |
| `TODO (Amine)`: rollback, multibranch, Slack | | | | Amine |

**Which deployment strategy, and why?** We used the three questions of the course: downtime, users exposed
first, time to roll back.

| | Docker (graded path) | Kubernetes rolling | Kubernetes blue-green |
|---|---|---|---|
| Downtime | a few seconds (stop, then start) | none (`maxUnavailable: 0`) | none |
| Users exposed first | 100 % | 100 %, one pod at a time | 0 % until the switch |
| Rollback | restart the previous container (kept stopped) | `rollout undo` | switch the Service back (seconds) |
| Cost | 1 container | 1 pod + 1 during the update | 2 pods all the time |

Downtime of a few seconds is acceptable for staging, so staging stays on recreate (Docker) or rolling
(Kubernetes). For production we added blue-green because a person can test the new version in
production before any user meets it, and the rollback is a selector change, not a redeploy. We did
not build a canary: with one replica and no application metrics we cannot compare a canary with
the rest, and the course says a canary needs good monitoring. Limit: each color has its own
SQLite file, so data written after a switch is not in the other color. With a shared database we
would need the expand / migrate / contract order before any column change.

**GitHub Actions or Jenkins?** We keep both. GitHub Actions gives a fast check on every
pull request, needs no server and is always on. Jenkins is the delivery pipeline: it is
the only one that reaches our Docker host, staging, production, the approval step and
Mailpit. Full comparison: `docs/GITHUB_ACTIONS_VS_JENKINS.md`.

## 5. How we worked

- Scrum on Trello: 3 sprints, a Definition of Done, one card per feature with its owner.
- One branch per change (`<firstname>/...`), one pull request, reviewed by another member
  before merge. Since 2 December, `main` is protected: a pull request and 1 approval are
  required.
- The pull requests #1 to #4 (initial setup, 21 to 22 November) were merged before the
  review rule was in place; since #6, every change goes through a reviewed pull request.
  #1 to #4 got a post-merge review comment on 1 December.

## 6. Problems we met and how we solved them

**1. The image went to the wrong Docker Hub account.** The image name was written by hand
(`aminebougui/kilostravel-backend`) while the Jenkins credential held another account's
token, so the push would have been refused. Fix: `IMAGE_REPO` is now built from
`DOCKERHUB_USER`, the same setting as the credential, and the build stops with a clear
message if it is empty.

**2. Merges stopped starting builds.** After the shared Jenkins was recreated, the merges
of pull requests #12 and #13 started no build: the job had no triggers. Jenkins registers
the `pollSCM` and cron triggers of a Jenkinsfile only after running it once. Fix: one
manual "Build Now" (run #11); the job configuration then showed Poll SCM `H/5 * * * *`
and the nightly cron again.

**3. The first security scan found 14 HIGH vulnerabilities.** Before Trivy, the
dependencies already had 5 CRITICAL advisories (4 in Pillow 10.2.0, 1 in python-jose 3.3.0), so the
new stage would have failed every build: we upgraded both first. Trivy's first run (#11)
then found 0 CRITICAL and 14 HIGH. We kept CRITICAL as the only blocking threshold,
upgraded FastAPI (with Starlette), python-multipart, google-cloud-vision and setuptools,
moved the dev tool `black` out of the production image and pinned the base image to
`python:3.11.18-slim-trixie`. Run #12: 1 HIGH left, in a Debian package whose fix comes
with the next base image patch. The 42 tests passed at each step.

Also met: with 4 uvicorn workers, one crashed at start-up with
`table users already exists` (every worker created the tables at once); the image now
starts 1 worker by default (`WEB_CONCURRENCY`).
**4. Jenkins crashed in a loop after the image changed.** The new Jenkins image runs as
user 1000, but the `jenkins_home` volume still held files owned by root from the old
container, so Jenkins could not write and kept restarting. Fix: `chown` of the volume to
the Jenkins user, then restart. Since the configuration is code, a rebuilt Jenkins comes
back with the same users, credentials and job; only the volume needed repair.

## 7. Screenshots

The list and status of the 13 screenshots is in `screenshots/README.md`.

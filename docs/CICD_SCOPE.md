# CI/CD project: app scope, tests and pipeline

## Features in scope

The pipeline builds, tests and ships the **backend API** (FastAPI). Four features are in scope:

| Feature | Addresses | Logic that is tested |
|---|---|---|
| Auth | `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `GET /api/v1/auth/me` | password rules, hashing, JWT tokens |
| Baggage credit | `POST /api/v1/flights/`, `POST /api/v1/flights/{id}/credit`, `GET /api/v1/baggage/credit` | unused kg x flight-type multiplier (`app/services/baggage_credit.py`) |
| Wallet | `GET /api/v1/wallet/`, `GET /api/v1/wallet/stats`, `POST /api/v1/transactions/debit` | balance check, service fee, dashboard estimates |
| IATA lookup | `GET /api/v1/iata/airports`, `POST /api/v1/flights/lookup-allowance` | airport search, fallback flight-type rule |

Out of scope (they need paid API keys or system tools): Stripe payments and subscriptions, OCR ticket scanning, Amadeus, SMTP e-mails, push notifications, the Next.js frontend. They stay in the repo but are left out of the coverage measure (`backend/.coveragerc`).

## Health and smoke test

| Check | Request | Exact expected answer |
|---|---|---|
| Health | `GET /health` | `200`, `"status": "healthy"` |
| Smoke test | `GET /api/v1/baggage/credit?flight_type=international&allowed_kg=23&actual_kg=18` | `200`, `{"flight_type":"international","unused_kg":5.0,"credit_kg":7.5}` |

The smoke-test address is public (no login, no database), so it works right after a deployment.

## Tests

```
backend/tests/unit/   -> marker "unit": pure logic, no server, no database (25 tests)
backend/tests/http/   -> marker "http": calls the API over HTTP (17 tests)
```

The HTTP tests use a `client` fixture:
- `BASE_URL` not set: in-process app with an in-memory SQLite database (quick local run);
- `BASE_URL` set: a real running server (pipeline: local uvicorn, or the app container wired to PostgreSQL).

Run them from `backend/`:

```bash
pip install -r requirements.txt
pytest -m unit --junitxml=../build/test-results/unit.xml
pytest -m http --junitxml=../build/test-results/http.xml
# against a running server
BASE_URL=http://localhost:8000 pytest -m http
```

`RATE_LIMIT_ENABLED=false` turns the rate limiter off for automated tests (the register address allows 3 calls per minute).

## Pipeline (Jenkinsfile)

| Stage | Feature | What it does |
|---|---|---|
| Checkout | F1 | Jenkins reads the Jenkinsfile from Git ("Pipeline script from SCM") |
| Build | F2 | venv + `pip install -r backend/requirements.txt`, build archive in `build/dist/` |
| Secrets and dependencies | bonus | right after the build, in parallel: **gitleaks** (`zricethezav/gitleaks:v8.30.0`) reads the whole Git history, a new secret makes the build **red** (known false positives in `.gitleaksignore`), log `build/gitleaks.log`; **pip-audit** (`2.10.1`) checks the packages installed in `.venv`, a known vulnerability makes the build yellow (so no image), log `build/pip-audit.log` |
| Code quality | bonus | `flake8` on the backend with the rules in `backend/.flake8` (line length 120); any finding makes the build yellow (so no image), report archived as `build/flake8.log` |
| Tests: Unit tests // HTTP tests | F3 | two parallel stages; the HTTP stage starts uvicorn and calls it (`ci/run_http_tests.sh`) |
| HTTP tests vs PostgreSQL | bonus | `ci/docker-compose.ci.yml`: app container + PostgreSQL container + a tests container |
| Coverage | bonus | unit tests + server-side coverage of the HTTP run, combined; yellow under 70 % |
| Security scan (Trivy) | bonus | between the image and the push: Trivy (`aquasec/trivy:0.76.2`, pinned) scans the image; report of HIGH + CRITICAL archived as `build/trivy-report.log`; any CRITICAL that already has a fix makes the build **red**, so the image is not pushed (`--ignore-unfixed`: vulnerabilities without a fix are reported but do not block) |
| Docker image / Push | F7 / F8 | only when everything above is green: `docker build --target production`, image `<DOCKERHUB_USER>/kilostravel-backend:1.0.<build>` (account from `jenkins/.env`, never `latest`), pushed with the `dockerhub-creds` token inside `withCredentials`; push wrapped in `timeout` + `retry(3)`, `docker logout` after |
| post always | F4, F6 | `junit` reports, `archiveArtifacts ... fingerprint: true` |
| post success / unstable / failure / aborted | F11 | `emailext` to Mailpit (`team@kilostravel.local`), version `1.0.<build>` in the subject, links to the build and its test report |
| post cleanup | F12 | `cleanWs()`, runs last (after the e-mails) |

Failed tests make the build **yellow** (UNSTABLE) and the Docker stages are skipped. Tests that cannot run at all (import error, server not starting) make it **red**.

GitHub Actions (bonus): `.github/workflows/ci.yml` runs Build, then Unit tests and HTTP tests in parallel on every push and pull request, so GitHub shows a check on each commit. Comparison with this Jenkinsfile: [GITHUB_ACTIONS_VS_JENKINS.md](GITHUB_ACTIONS_VS_JENKINS.md).

Automatic triggers: `pollSCM('H/5 * * * *')` (about every 5 minutes) and `cron('H 2 * * *')` (nightly). The whole pipeline stops after 30 minutes.

Coverage measured locally: **77 %** (threshold 70 %).

## Distributed builds, monitoring and planned bonuses (Sprint 2 and 3)

Added on 10/12. The controller has 0 executors: every build runs on a Jenkins agent
(`agent-kais`: `linux docker deploy`, `agent-nesrine` and `agent-amine`: `linux docker`),
see `jenkins/README.md`. CD stages (F9, F10) use the label `deploy` and pull the image
from Docker Hub, because the build may have run on another agent.

| Item | Owner | Sprint | Depends on | Status |
|---|---|---|---|---|
| [CI] Jenkins agents, controller at 0 executors | Kais | 2 | none | merged (PR #21) |
| [Bonus] Monitoring: Prometheus + Grafana | Kais | 3 | agents | merged (PR #22) |
| [Bonus] Test matrix on several agents: Python 3.11 / 3.12 (3.10 and 3.13 cannot install the pinned requirements, see the `Test matrix` stage) | Kais | 3 | agents | in review |
| [Bonus] Alertmanager to Slack / Mailpit | Kais | 3 | monitoring | to do |
| [Bonus] Secret scan (gitleaks) + dependency audit (pip-audit) | Nesrine | 3 | F2 | merged (PR #29) |
| [Bonus] Load test k6 on staging, p95 gate before production | Nesrine | 3 | F9 | to do |
| [Bonus] Blue-green deployment behind nginx | Mohamed Amine | 3 | F10, rollback | to do (lowest priority: drop first if late) |

All due on 18/12. Each one is explained in the report (problem solved) and has a screenshot.

## Bugs fixed while writing the tests

- `register` crashed: `settings.FRONTEND_URL` did not exist.
- `transactions/debit` and `transfer` crashed: `Wallet.total_used_kg` does not exist (the column is `total_spent_kg`; transfers now count in `total_transferred_kg`).
- Old tests used passwords the app refuses, the wrong status code (200 instead of 201) and an address that does not exist (`/users/me` instead of `/auth/me`).

## Security scan (Trivy, bonus)

Added on 30/11. Before the stage, the dependencies were checked against the public
advisories (OSV): **Pillow 10.2.0** had 4 CRITICAL vulnerabilities (heap buffer
overflows in the TIFF, FlashPix and JPEG decoders, Ghostscript argument injection)
and **python-jose 3.3.0** had 2. Without an upgrade, the new stage would have
stopped every build. Fix: Pillow 13.0.0 and python-jose 3.5.0 (the 42 tests still pass).

One CRITICAL in python-jose (GHSA-3qf3-8w2g-rqmx, algorithm confusion with
DER-encoded public keys) has **no fix yet**. It does not apply here: the app signs
its tokens with HS256 and a secret key, and `jwt.decode` only accepts HS256
(`algorithms=[settings.ALGORITHM]`). `--ignore-unfixed` keeps it out of the gate;
it is still listed in the report. Long-term option: move to PyJWT.

Other findings (HIGH and lower: starlette, python-multipart, protobuf...) are in the
report and do not stop the pipeline.

First real run: build #11 (01/12) is green, Trivy found **0 CRITICAL and 14 HIGH**
(2 in Debian packages, 12 in Python packages). Agreed with Kais: CRITICAL stays the
blocking threshold; HIGH are listed in the report and summed up in one console line
(`Trivy: N fixable HIGH vulnerabilities ... not blocking`) so we can follow them.
Follow-up to lower the HIGH count:

| Finding | Fix |
|---|---|
| starlette 0.35.1 (3 HIGH) | FastAPI 0.109.0 -> 0.165.0, which brings Starlette 1.10.0 (Pydantic 2.5.3 -> 2.14.4, required by this FastAPI) |
| python-multipart 0.0.6 (5 HIGH) | 0.0.34 |
| protobuf 4.25.9 (1 HIGH) | google-cloud-vision 3.5.0 -> 3.16.0, which brings protobuf 7 |
| black 24.1.1 (1 HIGH) | dev tool: moved to `requirements-dev.txt` (black 26.10.1), installed only in the `development` stage, not in the production image |
| wheel / jaraco.context inside setuptools (2 HIGH) | setuptools 84.2.1 pinned in `requirements.txt` |
| Debian packages (2 HIGH) | base image pinned to `python:3.11.18-slim-trixie` (latest patch, reproducible builds); a Debian fix arrives with the next patch of that image. Vulnerabilities without any fix are skipped by `--ignore-unfixed` |

## Secret scan and dependency audit (gitleaks + pip-audit, bonus)

Added on 18/12. Problems solved: a token committed by mistake stays in the Git history
even after the file is fixed, and a Python package with a known vulnerability can reach
the image. Trivy only sees the finished image, at the end; these two checks run right
after the build and also look at the Git history.

**gitleaks** (`git` mode, 86 commits). First scan: 4 findings, all examples in the docs,
not real secrets: a placeholder `votre_cle_secrete...` (`START_HERE.md`), the public JWT
header `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9` followed by `...` (`docs/API.md`, twice)
and `Bearer YOUR_TOKEN` (`docs/OCR_TESTING_GUIDE.md`). They are listed by fingerprint
in `.gitleaksignore`, so any other finding fails the build. Checked with a fake AWS key
in a throwaway commit: gitleaks exits with code 3 and the stage turns red.

**pip-audit** on the packages of `.venv` (`pip freeze`, so the transitive ones too). First
scan: 4 advisories.

| Package | Advisory | Decision |
|---|---|---|
| python-dotenv 1.0.0 | PYSEC-2026-2270 (symlink followed when rewriting `.env`) | fixed: 1.2.2 |
| pytest 7.4.4 | PYSEC-2026-1845 (`/tmp/pytest-of-{user}` directories) | fixed: 9.0.3, the 42 tests pass |
| python-jose 3.5.0 | PYSEC-2026-4298 = GHSA-3qf3-8w2g-rqmx, no fix | accepted: see the Trivy section, HS256 only and `algorithms=[settings.ALGORITHM]` at decode |
| ecdsa 0.19.2 (via python-jose) | PYSEC-2026-1325, timing attack on ECDSA signing, no fix planned | accepted: the app never signs with ECDSA (HMAC HS256 only) |
| pillow 13.0.0 | CVE-2026-137940 = GHSA-rr9w-vmjp-9cg9 (medium, published 2026-12-22), crash on `ImageMath` divide/modulo, no fix released | accepted until a fixed Pillow is released: the app only uses `PIL.Image`, never `ImageMath` |

The accepted ones are ignored by id (`PIP_AUDIT_IGNORE` in the Jenkinsfile), so a new
advisory on the same packages is still reported.


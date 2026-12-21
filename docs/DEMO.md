# Demo script (about 10 minutes)

Before starting: Jenkins up (http://HOST:8080), `agent-kais` online, Mailpit on
http://HOST:8025, Docker Hub tab open. Log in as `kais`, `nesrine` or `amine`.

| # | Show | How | What to point at |
|---|---|---|---|
| 1 | The pipeline from Git | Open `kilostravel-pipeline`, then `Jenkinsfile` on GitHub | Jenkins reads the file from the repo (F1) |
| 2 | A staging run | *Build with Parameters*: `DEPLOY_ENV=staging`, `APP_VERSION=1.0` | Stage view: build, tests in parallel, coverage, scan, push, deploy to 8081 |
| 3 | Test and coverage reports | Open the finished build: *Test Result*, artifacts | JUnit (F4), fingerprinted artifacts (F6) |
| 4 | Docker Hub | Tags of `kilostravel-backend` | Tag `1.0.<build>`, never `latest` (F7, F8) |
| 5 | Staging | `curl http://HOST:8081/health` | `{"status":"healthy","environment":"staging"}` |
| 6 | Production with approval | Build with `DEPLOY_ENV=production`, click *Deploy to production* | Nothing deploys before the click (F10); answer on 8082 |
| 7 | E-mail and Slack | Mailpit inbox, Slack channel | Version in the subject, links to the build (F11) |
| 8 | A broken change | Push a branch with a failing test, open a pull request | `kilostravel-multibranch` builds the PR, goes yellow or red, never deploys |
| 9 | Rollback | Run `kilostravel-rollback`: `TARGET_ENV=production`, `ROLLBACK_TAG=<older tag>`, approve | Production runs the old tag; `docker ps` label `org.opencontainers.image.version` |
| 10 | Failed rollback is safe | Same job with a tag that does not exist | The pull fails, the current container keeps running |

Check before the demo: run steps 2 and 6 once, so two tags exist for step 9.

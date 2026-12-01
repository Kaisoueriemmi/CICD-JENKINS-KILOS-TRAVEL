# Contributing to KilosTravel (CI/CD project)

Team: **Kais Oueriemmi**, **Nesrine Bousrih**, **Mohamed Amine Bougueddima**.
Board: Trello `CID-JENKINS-PROJECT` (one card = one branch = one pull request).

Every change reaches `main` through a pull request reviewed by another member.
Nobody pushes directly to `main`.

## 1. Set up your Git identity (once)

Commit from **your own** GitHub account so your work shows under
*Insights > Contributors*:

```bash
git config --global user.name  "<your GitHub username or full name>"
git config --global user.email "<an email added to your GitHub account>"
git config user.name && git config user.email   # check
```

If the email is not linked to your GitHub account, GitHub will not count the
commits as yours (*Settings > Emails* on GitHub).

## 2. Branches

Name: `firstname/feature-name`, lowercase, words separated by `-`.

| Example | Card |
|---|---|
| `kais/http-tests` | [CI] F3 Unit + HTTP tests |
| `nesrine/docker-image-push` | [CI] F8 Push image to Docker Hub |
| `amine/staging-stage` | [CD] F9 Deploy to staging |

```bash
git switch main && git pull
git switch -c amine/staging-stage
```

One branch per card. Keep it short-lived: open the pull request as soon as the
card's acceptance criteria are met.

## 3. Commits

- Small: one logical change per commit.
- Message in the imperative, explains *what* changed, first line 72 characters or less:
  - Good: `Add HTTP test for /health`, `Deploy to staging on port 8081`
  - Refused: `update`, `fix`, `wip`, `changes`
- Add a body after a blank line when the *why* is not obvious.
- Never commit secrets: `.env` files stay local (`.env.example` shows the keys).

## 4. Pull requests

1. Push your branch: `git push -u origin amine/staging-stage`.
2. Open a PR to `main`, fill in the template, and put the Trello card link in it.
3. Ask another member to review it. The reviewer reads the diff and approves it or
   leaves comments. You cannot approve your own PR.
4. The Jenkins pipeline must be green (or the PR explains why it is yellow).
5. The **author** merges after approval, deletes the branch, and moves the
   Trello card to *Testing* / *Done*.

Reviewers check: the change does what the card says, the tests pass, no secret is
committed, the commit messages are clear, and the README/docs are updated.

## 5. Work split

Each member commits in the app, the tests or the Jenkinsfile through their own
features.

| Member | Pipeline features | Other work |
|---|---|---|
| Kais | F1 SCM job, F2 Build, F3 parallel tests, F4 JUnit, F6 archive, F12 cleanWs (done) | App scope + `/health`, shared Jenkins, coverage, triggers, timeouts/retries, app + DB containers (done) |
| Nesrine | F7 Docker image, F8 Push to Docker Hub, F11 Email (Mailpit) (done) | Dockerfile, HEALTHCHECK, flake8 stage, Trivy scan, GitHub Actions (done); report (planned) |
| Mohamed Amine | F5 Parameters, F9 Staging (8081), F10 Production (8082) (planned) | Git workflow, README (done); rollback job, multibranch, Slack, demo (planned) |

The README's Status columns show what is merged today. The full list is on the
Trello board.

## 6. Run the tests before pushing

```bash
cd backend
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
RATE_LIMIT_ENABLED=false pytest -m unit
RATE_LIMIT_ENABLED=false pytest -m http
```

See [docs/CICD_SCOPE.md](docs/CICD_SCOPE.md) for the tests and the pipeline stages.

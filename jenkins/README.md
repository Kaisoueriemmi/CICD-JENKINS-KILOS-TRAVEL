# Shared Jenkins (Docker)

One Jenkins for the whole team, in a Docker container, configured as code.

| File | Role |
|---|---|
| `Dockerfile` | Jenkins LTS + Docker client + Compose plugin + plugins |
| `plugins.txt` | Plugins (Pipeline, Blue Ocean, Docker Pipeline, JUnit, Workspace Cleanup, Email Extension...) |
| `casc.yaml` | Users (kais, nesrine, amine), credentials `github-creds` and `dockerhub-creds`, Mailpit, job `kilostravel-pipeline` |
| `docker-compose.jenkins.yml` | Jenkins (8080) + Mailpit (8025 web, 1025 SMTP) |
| `.env.example` | Secrets to fill in `.env` (never committed) |

## Start

```bash
cd jenkins
cp .env.example .env      # fill in passwords and tokens
docker compose -f docker-compose.jenkins.yml up -d --build
```

Variables read by `casc.yaml` and the compose files: `KAIS_PASSWORD`,
`NESRINE_PASSWORD`, `AMINE_PASSWORD`, `GITHUB_USER`, `GITHUB_TOKEN`,
`DOCKERHUB_USER` (controller only: `casc.yaml` passes it to every agent), `DOCKERHUB_TOKEN`,
`SLACK_WEBHOOK_URL` (optional, empty = no Slack), `JENKINS_PUBLIC_URL`,
`DOCKER_GID`; on an agent PC also `JENKINS_URL`, `AGENT_NAME`, `AGENT_SECRET`.
Add any that your `.env.example` lacks.

`GITHUB_TOKEN` (fine-grained) needs read access to *Contents*, *Metadata* and
*Pull requests*: the multibranch job lists branches and pull requests through
the GitHub API. It builds only `main` and `PR-<n>` (see `headRegexFilter` in
`casc.yaml`), so the first scan does not start a build for every old branch.

- Jenkins: http://HOST:8080 (one login per member)
- Mailpit: http://HOST:8025
- Team access: Tailscale to the host PC, or a small VPS

Check that Jenkins can use Docker:

```bash
docker exec kilostravel-jenkins docker ps
```

## Backup

```bash
docker run --rm -v jenkins_jenkins_home:/data -v "$PWD":/backup alpine \
  tar czf /backup/jenkins_home-$(date +%F).tgz -C /data .
```

(The volume name is `<folder>_jenkins_home`: check it with `docker volume ls`.)

## Changing the config

`casc.yaml` is re-applied at each start. Edit it, then `up -d --build`.
Every change goes through a pull request, like the rest of the code.

## Agents (distributed builds)

The controller has **0 executors**: every build runs on an agent
(`agent { label 'linux && docker' }` in the Jenkinsfile).

| Node | Labels | Where |
|---|---|---|
| `agent-kais` | `linux docker deploy` | Kais's PC (also hosts staging 8081 / production 8082), **2 executors** |
| `agent-nesrine`, `agent-amine` | `linux docker` | their own PCs, through Tailscale |

1. Start the controller (`docker-compose.jenkins.yml`): casc.yaml creates the three nodes.
2. Get the node secret: Manage Jenkins > Nodes > `agent-xxx` (or Script Console:
   `jenkins.model.Jenkins.get().getComputer('agent-xxx').getJnlpMac()`).
3. On the agent PC: fill `.env` (`JENKINS_URL`, `AGENT_NAME`, `AGENT_SECRET`), then
   `docker compose -f docker-compose.agent.yml up -d --build`.
4. The node turns online; a build that says "Waiting for next available executor on
   'linux && docker'" has no online agent.

Why agent-kais has 2 executors: the whole run holds one executor (top-level
`agent`), and *Deploy to staging* / *Deploy to production* ask for another one with
`agent { label 'deploy' }`. If the run itself is on agent-kais (always the case when
it is the only agent online), a single executor would make the deploy stage wait for
itself until the 30 min timeout.

## Monitoring (Prometheus + Grafana)

Why: see the build queue, busy executors and the health of each agent PC before builds
start waiting (a full disk takes the only agent offline, like the 2:07 incident).

```bash
cd jenkins
docker compose -f docker-compose.jenkins.yml -f docker-compose.monitoring.yml up -d --build
```

- Grafana: http://HOST:3000 (admin / `GRAFANA_ADMIN_PASSWORD`), dashboard *KilosTravel CI*
- Prometheus: http://HOST:9090 (Status > Targets, Alerts)
- Jenkins metrics: http://HOST:8080/prometheus (plugin `prometheus`)
- Each agent PC also starts `node-exporter` (in `docker-compose.agent.yml`, port 9100).
  Put the Tailscale IP of each agent in `monitoring/targets/node-exporter.yml`.
  Set `TAILSCALE_IP` (this PC's Tailscale IP) in the agent `.env`: port 9100 is bound to it,
  so the machine metrics stay inside the tailnet. On Docker Desktop (Windows/Mac) node-exporter
  measures the Docker VM, not the PC itself (the disk panel is still meaningful).
  There is no Alertmanager: alerts show up in Prometheus (Alerts) and Grafana only.
- Alerts (`monitoring/alerts.yml`), each with a `severity` label and an `action`:

  | Alert | Condition | for | severity |
  |---|---|---|---|
  | JenkinsDown | `up{job="jenkins"} == 0` | 5m | critical |
  | JenkinsNotReady | `default_jenkins_up == 0` | 5m | critical |
  | JenkinsNodeOffline | `jenkins_node_offline_value > 0` | 2m | warning |
  | BuildQueueStuck | `jenkins_queue_size_value > 3` | 10m | warning |
  | PipelineFailing | `increase(default_jenkins_builds_failed_build_count_total{jenkins_job="kilostravel-pipeline"}[1h]) >= 3` | 1m | warning |
  | DeployPipelineRed | last result of `kilostravel-pipeline` is FAILURE | 30m | warning |
  | AgentMachineDown | node-exporter of an agent does not answer | 2m | warning |
  | AgentDiskAlmostFull | under 15 % free disk on an agent | 5m | warning |

  We alert on what users feel (nobody can build, builds wait, main stays red), not on
  CPU: those are only graphed. `for:` keeps a short restart quiet (pending, never firing).
- Metric names come from our own `/prometheus/` page, not from the slides: this plugin
  version names the failure counter `default_jenkins_builds_failed_build_count_total`
  (with `_total`). Proof: `docs/evidence/monitoring/`.
- The rules are tested like code: `monitoring/alerts.test.yml` feeds fake series to
  `promtool test rules` (a 2-minute restart sends nothing, a 6-minute outage fires
  JenkinsDown, a queue at 8 for 3 minutes sends nothing...). The pipeline stage
  **Validate monitoring rules** runs it on every build:

  ```bash
  docker run --rm -v "$PWD/jenkins/monitoring:/m" -w /m --entrypoint promtool \
      prom/prometheus:v2.55.1 test rules alerts.test.yml
  ```
- Console timestamps: `options { timestamps() }` in the Jenkinsfile, so a slow build
  shows which step took the time (dashboard says *that* it is slow, the console says *why*).

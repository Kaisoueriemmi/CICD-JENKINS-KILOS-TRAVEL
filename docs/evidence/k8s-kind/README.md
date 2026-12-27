# Kubernetes bonus: run on a kind cluster (2026-12-27)

Throwaway single-node kind cluster, `main` at `0ed024b`, image built locally
(`backend/Dockerfile`, target `production`) and loaded with `kind load`, no registry push.

The deploy, smoke test and rollback commands are the `sh` blocks of
`deployToKubernetes` in the `Jenkinsfile`, run from a shell. **Jenkins itself was not
used**: the `kubeconfig` and `kilostravel-secret-key` credentials and the stage logic
are still untested.

| File | Case | Result |
|---|---|---|
| 01, 02 | first deploy, staging and production | rolled out, both smoke checks OK |
| 03 | production 1.0.1 to 1.0.2 | rolling update OK |
| 04, 04b | tag that does not exist (1.0.99) | rollout timeout, automatic `rollout undo`, `/health` answered during the whole run |
| 05 | image with a wrong credit result (1.0.3, built for this test) | rollout OK, smoke test failed, automatic `rollout undo` to 1.0.2 |
| 06 | `rollout history`, then a manual `rollout undo` | see the warning below |

1.0.1 and 1.0.2 are the same image under two tags.

**Warning.** `rollout undo` goes to the previous revision. Right after an automatic
rollback, the previous revision is the broken one: the manual undo in 06 put 1.0.3 back.
After an automatic rollback, do not run a plain `rollout undo`; use
`--to-revision=<n>` (see `kubectl rollout history`).

The local kubectl (1.30) is older than the cluster (1.37), outside the supported skew.

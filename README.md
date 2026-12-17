# k8s-cicd-self-hosted-runner

A CI/CD pipeline for a PHP web app, built on a self-hosted GitHub Actions runner that lives inside a private K3s cluster. A push to `main` builds a container image, tags it with the commit SHA, deploys it to Kubernetes, and rolls back automatically if the rollout fails. A daily drift check compares a hand-managed production server against the repo and alerts through Prometheus and Discord.

Everything here was built and tested on my Proxmox homelab (December 2026). Names, hostnames and IP addresses are generic on purpose, and no secrets are in this repo.

## The problem

Deploying by hand was slow, easy to get wrong and hard to undo. Each release meant building an image, pushing it and updating Kubernetes manually, with nothing recording which version was live.

A second risk: the production server is updated by hand, so changes made directly on it never reach the repo or the image. The running code and the saved code drift apart.

**Goal:** a change saved to GitHub is built, tagged with its commit, deployed to Kubernetes and rolled back automatically if the deploy fails. Any difference between production and the repo gets flagged.

## Architecture

```mermaid
flowchart LR
  dev[git push to main] --> gh[GitHub Actions<br/>build job, GitHub cloud]
  gh -->|push image tagged with SHA| reg[(Container registry)]
  gh --> run[Self-hosted runner<br/>inside the private network]
  run -->|kubectl set image<br/>rollout status<br/>rollout undo on failure| k8s[K3s cluster, 3 nodes]
  reg -->|image pull| k8s
  run -->|daily drift check<br/>read-only SSH key| prod[Production VM<br/>updated by hand]
  run -->|metric per differing file| pg[Pushgateway]
  pg --> prom[Prometheus] --> alert[Alertmanager] --> discord[Discord]
```

## What it does

| Piece | What it does |
| --- | --- |
| Build job | On push to `main`, lints, builds the image on GitHub's cloud, tags it with the short commit SHA and pushes it to the registry (about 1 minute). |
| Deploy job | Runs on the self-hosted runner: `kubectl set image` with the new tag, then `kubectl rollout status` to wait for it (about 35 seconds). |
| Automatic rollback | If `rollout status` fails, the job runs `kubectl rollout undo` and marks the run as failed. |
| Drift check | Daily workflow plus a manual trigger. Hashes every web file on the production server, compares with the repo and reports `changed` and `stray` files to Prometheus and Discord. |
| SLI | Availability error ratio recorded in Prometheus from real request data, for production and for the Kubernetes copy. |

## Pipeline files

Both workflows are in [`examples/`](examples/) with generic names. They sit there on purpose: files in `.github/workflows/` run on GitHub, and a public repo should never be able to start jobs on a self-hosted runner. In the private repo they live in `.github/workflows/`.

| File | Trigger | What it does |
| --- | --- | --- |
| [`examples/build-deploy.yml`](examples/build-deploy.yml) | Push to `main` (docs-only changes ignored) or manual | **Build** on GitHub's cloud: PHP syntax check, image tagged with the 7-character commit SHA, pushed to the registry. **Deploy** on the self-hosted runner: `kubectl set image`, wait with `rollout status` for up to 180 seconds, and `rollout undo` plus a red run if it fails. Runs never overlap and are never cancelled midway. |
| [`examples/drift-check.yml`](examples/drift-check.yml) | Daily at 13:17 UTC or manual | Fetches file hashes from production over the restricted SSH key, compares them with the repo's git blob hashes, and writes one metric per `changed` or `stray` file plus a last-success timestamp. It refuses to push if the hash list looks truncated, so an empty list never reads as "no drift". The result goes to the Pushgateway. |

## Design decisions

| Decision | Why |
| --- | --- |
| Self-hosted runner | The cluster is private. GitHub cannot reach it, so the runner pulls work out. No inbound ports are open. |
| Tag images with the commit SHA | Shows exactly which code is live and makes rollback precise. |
| Private repo only | A self-hosted runner must never serve a public repo, because anyone's pull request could run code on the runner host. |
| Rollback inside the pipeline | `kubectl rollout undo` on a failed rollout means a bad release cannot leave the cluster broken. |
| Repo as source of truth | A drift check flags changes made directly on a server instead of trusting that nobody does it. |

## Security

- **No secrets in Git or in the image.** Runtime config comes from Kubernetes Secrets passed to pods as environment variables. Registry credentials are repository secrets read from `secrets`, never from the workflow file. History and the final image files were scanned for private keys and token patterns.
- **Least-privilege runner.** The runner does not use cluster admin. It uses a dedicated ServiceAccount that can read and patch one deployment, read replica sets (which rollback needs) and read one service. Reading secrets, deleting deployments, creating pods and listing nodes were all tested and refused with `Forbidden`.
- **Restricted SSH for the drift check.** The runner's key only works for a locked user with no password. The key is limited with `restrict` and a forced command that only prints file hashes. Asking it to run `cat /etc/passwd` still returned only hashes, so the most a compromised runner could read is a list of hashes.
- **Backup files blocked.** The first drift check found backup copies of source files that the web server would download. A server-wide rule now returns 403 for names containing `.bak`, `.old`, `.orig`, `.save`, `.swp`, `.tmp` or `.sql`, or ending in `~`.

## Tested

**Rollback test.** I pushed a commit that made the health endpoint return HTTP 500, so the new pod never passed its readiness check.

- The two old pods stayed `1/1 Running` the whole time, so the site stayed up.
- The deploy job waited 3 minutes, ended red and undid the rollout. Rollout history showed the broken revision followed by a rollback revision.
- An existing crash-loop alert fired for the broken pod, so monitoring noticed the bad release independently of the pipeline, and sent a resolved message about 4 minutes later.
- Reverting the commit built and deployed the fixed code in about 1 minute 18 seconds.

In total: one good deploy, one automatic rollback and one recovery deploy, all from `git push`.

![Pipeline runs: the red run is the deliberate rollback test, the next green run is the recovery](docs/build-deploy-runs.png)

**Drift alert test.** A fake metric was pushed first and the alert reached Discord. Then I created a harmless file on the production server and ran the workflow: a firing alert named the file with `kind = stray`. Removing the file and re-running produced the resolved message.

**Least-privilege rollback.** After switching the runner to the limited account, I tested rollback by hand: a non-existent image tag timed out after 60 seconds as planned, `rollout undo` restored the previous image and the rollout finished. Running the rollback through the workflow with a deliberately broken commit under the limited account is still to do.

## Drift check

The workflow runs daily and can be started by hand. It asks the production server for a hash of every web file and sorts differences into two kinds:

- `changed`: the file differs from the repo.
- `stray`: a file on production that is not in the repo, such as a forgotten backup.

Secrets, vendored libraries and the `.well-known` folder are left out of both sides. Results go to a Pushgateway as one metric per differing file. Each push replaces the last one, so an alert clears by itself when the files match again. A second rule fires if no check has succeeded for 2 days, so a silent failure is never mistaken for "no drift".

![Daily drift check runs, scheduled and manual](docs/drift-check-runs.png)

When an alert fires: look at the file and its modified time, decide whether the change was intentional, then either commit it (the pipeline deploys it) or restore production from the repo. A one-command sync script copies changed files from production into a clone of the repo, lists them for review, scans for secret patterns, and asks before committing and pushing.

## Service level indicator

An SLI measures how well the service works: good events divided by all events. Here, good is a 2xx or 3xx response, bad is a 5xx response, and all 4xx responses are ignored because the client causes them. Over a third of the traffic on the Kubernetes copy was 404s from bots probing for pages, so counting them as successes would have flattered the numbers.

Recording rules in Prometheus store the error ratio over 5 minutes, 30 minutes, 1 hour, 6 hours and 1 day, plus the request rate, for production (from tunnel metrics) and for the Kubernetes copy (from ingress metrics). Prometheus keeps 15 days of data, so any SLO window has to be 14 days or less.

An SLO target and burn-rate alerts are **not built yet**. The plan is to set the target from about two weeks of real data.

## Lessons learned

- **Failed jobs keep alerting.** An alert on `kube_job_status_failed > 0` stays true as long as the CronJob keeps old failed jobs. I changed the rule to count only jobs that started in the last hour, and left a separate stale-check rule to cover a check that stops succeeding:

  ```
  (kube_job_status_failed{namespace="app"} > 0)
    and on(namespace, job_name)
  (time() - kube_job_status_start_time{namespace="app"} < 3600)
  ```

- **Sessions and replicas.** With two replicas, the app's PHP sessions were stored per pod, so requests alternating between pods looped back to the login page, which tripped a CDN rate-limit rule and blocked my own IP. The fix was cookie-based session affinity on the ingress, and the rate limit stayed as it was. I found the cause by counting redirects per pod in the logs.
- **Package updates need a restart.** After an overnight package update, the web server kept running with PHP libraries that no longer matched the extension files on disk. Database pages returned 500 because the `mysqli` class could not load. The log showed `undefined symbol` errors at startup, and a restart fixed it. I'm adding an HTTP monitor on the login page that alerts on anything other than 200.
- **Check the runner's file access.** The first deploy failed because the runner service could not read the root-only cluster config. Pointing `KUBECONFIG` at a readable file in the runner's `.env` fixed it.

## Status

Built and tested: build, deploy, automatic rollback, daily drift check with Discord alerts, least-privilege runner, restricted SSH key, SLI recording rules and Grafana panels.

Not built yet: SLO target and burn-rate alerts.

## Related projects

- [k8s-production-monitoring](https://github.com/pobournex/k8s-production-monitoring): Prometheus, Grafana and Alertmanager for the same cluster.
- [pobournex-cluster-ops](https://github.com/pobournex/pobournex-cluster-ops): GitOps for the K3s cluster with Argo CD.
- [eks-cicd-pipeline](https://github.com/pobournex/eks-cicd-pipeline): a Jenkins, Terraform and EKS pipeline, for contrast with this self-hosted-runner approach.

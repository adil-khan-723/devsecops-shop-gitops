# devsecops-shop-gitops

What runs in the Kubernetes clusters of the DevSecOps Shop project (the app, infra and CI live in the `devsecops-shop` repo).

**Argo CD watches this repo** and keeps each cluster matching it. Nobody runs `kubectl apply` by hand, and CI never touches the cluster: CI only commits new image tags here, through a GitHub App bot.

| Folder | What's in it |
|---|---|
| `bootstrap/` | The root Argo CD Application (app-of-apps) |
| `charts/service/` | The shared Helm chart used by every service |
| `platform/` | Cluster add-ons: Load Balancer Controller, External Secrets, Kyverno + policies, monitoring |
| `apps/` | Workloads: products, orders, payments, redis, db-bootstrap |
| `envs/{local,staging}/` | Per-environment overrides, image tags, and `infra-outputs.yaml` (staging) |

Rollback = `git revert` the commit that changed the image tag.

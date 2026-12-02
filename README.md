# devsecops-shop-gitops

What runs in the Kubernetes clusters of the DevSecOps Shop project (the app, infra and CI live in the `devsecops-shop` repo).

**Argo CD watches this repo** and keeps each cluster matching it. Nobody runs `kubectl apply` by hand (once Argo CD is installed; until then the manifests are applied to the local kind cluster with kubectl), and CI never touches the cluster: CI only commits new image tags here, through a GitHub App bot.

| Folder | What's in it |
|---|---|
| `bootstrap/` | The root Argo CD Application (app-of-apps) |
| `platform/` | Cluster add-ons, installed by Argo CD from their official charts: Load Balancer Controller, External Secrets, Kyverno + policies, monitoring |
| `apps/` | Workloads as plain Kubernetes YAML, **the same files on kind and on AWS**: products, orders, payments, redis, db-bootstrap. Image tags live here |
| `envs/{local,staging}/` | Only what differs per cluster: the `shop-settings` ConfigMap and objects that exist in one place only (staging: TargetGroupBindings, ExternalSecrets, the image-signature policy; local: Postgres, mock login server, local edge) |

Images use the ECR name everywhere. On kind, the image is built on the laptop, tagged with that exact name and copied in with `kind load` (`imagePullPolicy: IfNotPresent`, so nothing is pulled).

Rollback = `git revert` the commit that changed the image tag.

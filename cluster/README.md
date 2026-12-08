# cluster (local only)

These files stay on your laptop. They are NOT pushed to GitHub.

- `kind-config.yaml`  - creates the one-node kind cluster `aoa` and maps localhost:8081/8082/8083 to the NodePorts 30081/30082/30083.
- `argocd-insecure.yaml` - makes the Argo CD UI serve plain HTTP (local lab only).
- `argocd-app-health.yaml` - teaches Argo CD how to judge an Application's health, so sync waves wait for each child to be Healthy.

Used in Part 6 of the guide:

    kind create cluster --config kind-config.yaml
    kubectl -n argocd patch configmap argocd-cmd-params-cm --patch-file argocd-insecure.yaml
    kubectl -n argocd patch configmap argocd-cm --patch-file argocd-app-health.yaml

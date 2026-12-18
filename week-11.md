## Week 11: operators, RBAC and the Online Boutique shop

| File | What it does |
|---|---|
| `cnpg-cluster.yaml` | A two-instance PostgreSQL cluster run by the CloudNativePG operator. About ten lines of YAML become pods, volumes, Services and generated secrets, and the operator fails over to the replica if the primary dies. |
| `rbac.yaml` | A `pod-viewer` ServiceAccount, a `pod-reader` Role and a RoleBinding: it can read pods and their logs in `demo`, and nothing else. Checked with `kubectl auth can-i --as`. |
| `boutique/charts/microservice/` | One shared Helm chart for every Online Boutique service: a Deployment and Service, an optional Ingress, and probes. Hardened for the `restricted` Pod Security level: non-root, no privilege escalation, all capabilities dropped, RuntimeDefault seccomp and a read-only root filesystem. |
| `boutique/charts/redis/` | A small separate chart for `redis-cart`, the only service that keeps state (the carts), with the same hardening and TCP probes on 6379. |
| `boutique/values/` | One values file per service, holding only what's different: image, port, the addresses of the services it calls, and its resources. |
| `boutique/helmfile.yaml` | All twelve releases in one file, deployed into the `boutique` namespace with `helmfile sync`. One service can be updated with `--selector name=<service>`. |

### Run the shop

```bash
cd boutique
helmfile sync                                      # all twelve releases, waits until ready
kubectl --namespace boutique get pods
curl -s http://boutique.localtest.me:30080/ | grep -o '<title>.*</title>'
helmfile --selector name=frontend diff             # preview a change to one service
helmfile destroy && kubectl delete namespace boutique
```

On kind, Traefik from week 10 routes `boutique.localtest.me` to the frontend. The same `helmfile.yaml` ran unchanged on a two-node AKS cluster with Entra ID sign-in (`--enable-aad --enable-azure-rbac --disable-local-accounts`), reached through a Traefik load balancer locked to my IP. That cluster (`rg-aks-w11`) was deleted after the lab.

- An operator puts a DBA's knowledge into a controller: I declared a two-instance PostgreSQL, and when I deleted the primary, the operator promoted the replica and repointed the `-rw` Service with no input from me.
- One chart with a values file per service means a fix is made once and applies everywhere: hardening all eleven services was one change to one template. Helmfile then deploys the whole shop, or one service, from a single committed file.
- Kubernetes access works like Azure access: a Role is a role definition, a RoleBinding is a role assignment, and the namespace is the scope. On AKS with Azure RBAC, even a subscription Owner needs a data-plane role such as Azure Kubernetes Service RBAC Cluster Admin to use `kubectl`.

# Week 11: Kubernetes III, security and microservices (14–18 Dec 2026)

Phase 3, Kubernetes and AKS. Repos: [k8s-aks-labs](https://github.com/jasonwalker3003/k8s-aks-labs) (the `boutique/` folder), [docker-node-mongo](https://github.com/jasonwalker3003/docker-node-mongo) (Trivy check)

08:00 lessons: Defender for Cloud and Sentinel · DevSecOps · Azure Arc and Update Manager · Release strategies · Scenario: a secret leaked in a Git repo

## Tuesday's call map: Online Boutique

Who calls whom, from the project's README and architecture diagram.

- **The browser talks to one service: `frontend`**, through Traefik at `boutique.localtest.me` (one load balancer on AKS). Nothing else is exposed outside the cluster.
- **`frontend` calls:** `productcatalogservice` (the products), `currencyservice` (price conversion), `cartservice` (the cart), `recommendationservice` (other products you might like), `shippingservice` (shipping quotes), `adservice` (the ads), and `checkoutservice` (placing an order).
- **`checkoutservice` calls:** `cartservice`, `productcatalogservice`, `currencyservice`, `shippingservice`, `paymentservice` (charges the card) and `emailservice` (the order confirmation). It's the orchestrator of an order.
- **`recommendationservice` calls:** `productcatalogservice`.
- **The only service that keeps state is `cartservice`**, which stores carts in **Redis** (`redis-cart`). Everything else is stateless, so it can be restarted or scaled freely.
- **`loadgenerator`** pretends to be shoppers, sending requests to `frontend` so there's real traffic flowing.

Every service finds the others **by Service name and port** through cluster DNS (e.g. `cartservice:7070`), set in its environment variables. So one wrong service name or port in a values file breaks that call. And if `cartservice` or Redis is down, browsing still works but the cart and checkout don't.

## What I did

- **Monday, operators and RBAC.** Installed the CloudNativePG operator and asked it for a two-instance PostgreSQL with about ten lines of YAML (`cnpg-cluster.yaml`). Deleted the primary pod and watched the operator promote the replica and repoint the `-rw` Service, with no input from me. Wrote `rbac.yaml` (a `pod-viewer` ServiceAccount, a `pod-reader` Role and a RoleBinding) and proved with `kubectl auth can-i --as` that it could list pods in `demo`, and nothing else.
- **Tuesday, one chart for the shop.** Mapped the services (above), then wrote one shared `microservice` chart plus a small `redis` chart, with a values file per service holding only what's different: image, port, addresses and resources.
- **Wednesday, Helmfile on kind.** Installed Helmfile (checksum-verified) and described all twelve releases in `boutique/helmfile.yaml`. `helmfile sync` brought the whole shop up with one command. Scaled just the frontend with `--selector name=frontend`, leaving the other eleven alone.
- **Thursday, the shop on AKS with Entra ID.** Built a two-node cluster with `--enable-aad --enable-azure-rbac --disable-local-accounts`. Even as subscription Owner, `kubectl` was refused until I gave myself *Azure Kubernetes Service RBAC Cluster Admin*. Deployed the same `helmfile.yaml` by switching kubectl context, saw the pods spread over both nodes, checked the load, then deleted `rg-aks-w11`.
- **Friday, hardening and scanning.** Used `--dry-run=server` to see what the `restricted` Pod Security level would reject. Added pod- and container-level `securityContext` (non-root, no privilege escalation, all capabilities dropped, RuntimeDefault seccomp, read-only root filesystem) and probes to both charts. Added a Trivy scan to docker-node-mongo's pull requests, which failed with 25 HIGH findings before I fixed it (below).

## What clicked

- **An operator is automated operational knowledge.** A Deployment only keeps N pods alive. The CloudNativePG operator knew which pod was primary, failed over when I killed it and rebuilt the old primary as a replica: what a DBA would do, as a controller watching a custom resource.
- **RBAC in Kubernetes is the same model as Azure RBAC.** A Role is like a role definition, a RoleBinding like a role assignment, and the namespace like the scope. `kubectl auth can-i --as` is the "Check access" button.
- **Control plane vs data plane, again.** Owner on the subscription manages the AKS *resource*; using the Kubernetes API needs a data-plane role. It's exactly the Key Vault lesson from Week 6, which made it easy to explain.
- **One chart, many values files.** It's the Terraform module idea: write the template once, and each service states only its differences. A fix to the template (like this week's hardening) applies to all eleven services at once.
- **Helmfile is desired state for many releases.** The whole shop is one committed file. `diff`, `apply` and `--selector` give the same plan-then-apply habit as Terraform, per service.
- **Defence in depth on pods.** Each `restricted` setting closes a different door: no root, no escalating, no special Linux powers, no unusual system calls. And a read-only filesystem means a break-in can't drop tools onto disk.
- **Readiness vs liveness.** A failed readiness probe takes the pod out of the Service; a failed liveness probe restarts it. Dependency checks belong in readiness, or a database blip restarts every pod at once.
- **Supply chain.** A GitHub Action tag can be moved to point at malicious code (it happened to Trivy's own Action in March), so the pipeline downloads a pinned release and checks its SHA-256 before running it.

## What didn't click (yet), and what I got stuck on

- **Indentation in Helm templates.** Adding `securityContext` to `deployment.yaml`, I wasn't sure where it went, because the file has two `spec:` lines. The **first** is the Deployment's spec (replicas, selector), the **second** is the pod's spec. Pod-level settings go under the second one next to `containers:`; container-level settings go inside the container next to `resources:`. Replacing the whole file was easier than inserting lines.
- **Trivy failing the first build, and where the findings came from.** The image had 3 HIGH in Alpine's busybox and 22 HIGH in `tar`. I assumed they were in my app, but the Target column showed `tar` was inside **npm itself** (`/usr/local/lib/node_modules/npm`), shipped in the `node:24-alpine` base image. My own `node_modules` had 0. Fixed it with `RUN apk upgrade --no-cache`, and by deleting npm in the same `RUN` as `npm ci`, because the app doesn't need npm at runtime. Lesson: read the **Target** column first, and remove tools you don't need rather than only patching them.
- **I ran `apk upgrade` in my Ubuntu terminal.** `apk` is Alpine's package manager and only exists inside the image; WSL is Ubuntu (`apt`). Dockerfile `RUN` lines run inside the container being built, not on my PC.
- **Operators beyond the demo.** I've only used one operator, with defaults. I'd want to see backups, upgrades and monitoring configured through CloudNativePG before I'd be confident running a database on Kubernetes rather than a managed service like Azure Database for PostgreSQL.

## Commands worth remembering

```bash
kubectl auth can-i <verb> <resource> -n <ns> --as system:serviceaccount:<ns>:<sa>
kubectl auth can-i --list -n <ns> --as <identity>
helmfile --file boutique/helmfile.yaml sync
helmfile --file boutique/helmfile.yaml --selector name=frontend diff
helmfile --file boutique/helmfile.yaml --selector name=frontend sync
kubectl label --dry-run=server --overwrite namespace <ns> pod-security.kubernetes.io/enforce=restricted
kubectl auth whoami
./trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 <image>
```

## Clean-up and cost

- `rg-aks-w11` (with its `MC_` group, two nodes and load balancer) was deleted on Thursday.
- The shop has been removed from kind (`helmfile destroy`, then the `boutique` namespace deleted), and the `databases` namespace was deleted on Monday.

## Next week

AKS with Terraform (network, cluster, node pool, ACR), autoscaling with the HPA and cluster autoscaler, and the Bicep side-by-side comparison. It's a light week because of Christmas.

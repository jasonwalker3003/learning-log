Week 10: Kubernetes II

Phase 3, Kubernetes and AKS. Repo: k8s-aks-labs

What I did
Monday, ingress. Installed Traefik on my kind cluster with Helm (pinned version, my own traefik-values.yaml). Switched app-service from NodePort to ClusterIP, and wrote ingress.yaml to route app.localtest.me to the app and express.localtest.me to mongo-express, all through one port (30080).
Tuesday, Gateway API and storage. Did the same routing with Gateway API (gateway-route.yaml, an HTTPRoute attached to Traefik's Gateway). Proved MongoDB lost its data when the pod was deleted, then fixed that with a PersistentVolumeClaim and the Recreate strategy. Ran the Mosquitto demo, with a config file from a ConfigMap and a secret file from a Secret, both mounted as files, and watched the file update inside the running pod after patching the ConfigMap.
Wednesday, Helm. Wrote my own chart, charts/demo-app, with MongoDB as a StatefulSet with a headless Service. Checked it with helm lint and helm template, installed it into a shop namespace, deleted demo-mongo-0 to prove the data stayed, then upgraded to 3 replicas and rolled back to revision 1.
Thursday, AKS and ACR. Built a one-node AKS cluster (rg-aks-w10). Installed the same chart with the image from my ACR, and watched the pull fail with 401 Unauthorized. Fixed it with az aks update --attach-acr, confirmed with az aks check-acr, then stopped the cluster overnight.
Friday, Traefik on AKS. Installed Traefik behind an Azure load balancer locked to my IP, enabled the chart's Ingress with helm upgrade --reuse-values, and reached the app through the load balancer. Found the Azure managed disk behind the PVC in the MC_ group, uninstalled, then deleted the resource group. Updated the README.

What clicked
An ingress controller is just a reverse proxy running as pods. It reads the Host header and sends each request to the right Service. One entry point (and in the cloud one load balancer and public IP) for every app, instead of a NodePort or load balancer per Service. An unknown host gets a 404 from Traefik itself, which is a quick way to tell "routing problem" from "app problem".
Gateway API splits ownership. The platform team owns the Gateway (ports, certificates, who can attach); app teams own their HTTPRoutes. It's the same separation as infrastructure owning the firewall and apps requesting rules on it.
PVC vs PV. The claim is the request ("1 GiB, one node at a time"); the StorageClass creates the actual volume. The same YAML gave me a folder on kind and an Azure managed disk on AKS, so the app doesn't need to know which.
Recreate for a single database. A ReadWriteOnce disk can only attach to one node, and two mongod processes must never share a data folder, so the old pod has to stop before the new one starts. The cost is a short outage.
StatefulSet vs Deployment. Fixed pod names (demo-mongo-0), a DNS name per pod, and a claim per pod from volumeClaimTemplates. When the pod was deleted, it came back with the same name and the same disk, and the visit count carried on.
Helm maps onto what I already know. A chart plus values is like a Terraform module plus tfvars; helm template is like terraform plan; helm rollback creates a new revision, like git revert rather than git reset. The same chart ran on kind and AKS with only the values changed.
helm uninstall keeps the data. The PVC was created by the StatefulSet, not by Helm, and Kubernetes retains claims on purpose, so deleting data is always a separate, deliberate step.
AKS has two identities. The cluster identity manages Azure resources (load balancers, NSG rules, disks); the kubelet identity pulls images. --attach-acr creates one role assignment: AcrPull for the kubelet identity, scoped to the registry. There are no passwords or pull secrets, the same pattern as the VM reading Key Vault in Week 6.

What didn't click (yet), and what I got stuck on
YAML indentation in the Service. When I removed type: NodePort from app.yaml, I deleted the selector: line with it, so app: app sat directly under spec and kubectl rejected it as an unknown field, spec.app. Then I put selector: back but didn't indent app: app under it. Lesson: in YAML, indentation is the structure. Read the error's field path (spec.app), because it tells you exactly where the line ended up.
Where volumeMounts and volumes go. I wasn't sure where to put the volume pieces in mongo.yaml. volumeMounts belongs to the container (where it appears inside the container, e.g. /data/db); volumes belongs to the pod, at the same level as containers (what the volume is: the mongo-data claim). They're joined by name.
Gateway API vs Ingress in practice. I understand the ownership split, but I've only used one Gateway and one route. I'd like to see a real multi-team setup with TLS on the listener before I'd be confident designing one.
StatefulSets for real databases. My chart runs a single MongoDB pod. A proper replica set (several pods, each with its own disk, electing a primary) is the production version, and in Azure I'd more likely use a managed service such as Cosmos DB for MongoDB.

Commands worth remembering
bash
helm install <release> <chart> -n <ns> -f values.yaml --set key=value
helm template <release> <chart> | grep '^kind:'   # preview, no cluster changes
helm upgrade <release> <chart> -n <ns> --reuse-values --set key=value
helm history <release> -n <ns>
helm rollback <release> <revision> -n <ns>
kubectl get pvc,pv
kubectl -n <ns> get httproute <name> -o jsonpath='{.status.parents[0].conditions[*].type}'
az aks update -g <rg> -n <aks> --attach-acr <acr>
az aks check-acr -g <rg> -n <aks> --acr <acr>.azurecr.io
az aks stop / az aks start -g <rg> -n <aks>

Clean-up and cost
rg-aks-w10 (with its MC_ group, load balancer, public IP and managed disk) has been deleted.
The shop release and its PVC have been removed from kind.
The ACR in rg-iac-w06 is kept for the coming weeks.

Next week

Kubernetes III: operators, RBAC, deploying the microservices online shop to AKS, one shared Helm chart with Helmfile, production best practices, 
and Trivy image scanning.

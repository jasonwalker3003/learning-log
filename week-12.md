# Week 12: AKS with Terraform, autoscaling, Bicep side by side (21–24 Dec 2026)

Phase 3, Kubernetes and AKS, light week. Repos: [aks-terraform-cicd](https://github.com/jasonwalker3003/aks-terraform-cicd), [azure-linux-vm-bicep](https://github.com/jasonwalker3003/azure-linux-vm-bicep)

08:00 lessons: Landing zones and the Well-Architected Framework · DevOps ways of working · AWS for Azure engineers · GitOps and platform engineering · (Fri, Christmas Day) Design interview: an Azure landing zone for a 500-user firm

## What I did

- **Monday, the network in Terraform.** Created `aks-terraform-cicd` with remote state under a new key in my existing `tfstate` container. Read my registry as a data source, and planned a resource group, VNet and node subnet (`Plan: 3 to add`).
- **Tuesday, the cluster in Terraform.** Wrote last week's cluster as code on azurerm 5.16 (Microsoft's quickstart still uses 3.x): Entra ID with Azure RBAC, no local accounts, a tainted system pool and an autoscaling `apps` pool, Azure CNI overlay, plus AcrPull and my Cluster Admin role as role assignments. Applied it (7 resources), ran my Week 10 Helm chart on it from ACR, then destroyed it.
- **Wednesday, autoscaling.** Rebuilt the cluster with one `terraform apply`. Ran `php-apache` with an HPA and watched it scale out under load. Then used `fill` pods that only reserve CPU to force a Pending pod: the cluster autoscaler added a second `apps` node, and removed it again about 3 minutes after I scaled back to zero. `terraform plan` still said "No changes". Destroyed it.
- **Thursday, Bicep side by side.** Split my Week 3 VM into `network` and `vm` Bicep modules, added a `main.bicepparam` that reads my IP and SSH key from environment variables, and ran what-if (6 to create). Started `COMPARISON.md` (Terraform vs Bicep).

## What clicked

- **Data source vs resource is about ownership.** The registry outlives every cluster, so this project only *reads* it. `terraform destroy` can never delete it or the images in it.
- **One state container, one key per project.** Separate state files mean separate plans, separate locks and a smaller blast radius, without building new storage for every project.
- **Tutorials lag behind providers.** The quickstart pins azurerm 3.x; on 5.x the cluster needs a `node_provisioning_profile` block. Reading the upgrade guide and moving code across a major version is normal Terraform work.
- **System vs user pools.** The system pool runs CoreDNS, metrics-server and the network agents. `only_critical_addons_enabled` taints it, so my apps go to the `apps` pool and can't starve the add-ons.
- **Destroying nightly is a feature, not a risk.** Everything is in code and state lives elsewhere, so a rebuild takes about ten minutes and costs nothing while it's gone. It's also a small DR rehearsal each time.
- **The HPA and cluster autoscaler are a pair.** The HPA adds pods based on CPU *as a percentage of the request* (no request means `<unknown>`). When the new pods don't fit, they go Pending, and the cluster autoscaler adds a node. It removes the node when it's unneeded, never going below `min_count`. Because Terraform doesn't set the `apps` node count, the autoscaler owns that number and `plan` stays clean.
- **Bicep modules are the same idea as Terraform modules.** Parameters in, outputs out, and main wires them together. `.bicepparam` is like `terraform.tfvars`, and what-if is like `terraform plan`, but there's no state file: Azure is the record.

## What didn't click (yet)

- **Bicep's lack of state cuts both ways.** There's no state to protect, but in the default mode a resource I delete from the template stays in Azure. I want to try **deployment stacks**, which can clean those up, before I'd trust Bicep to remove things.
- **What-if noise.** I've read that what-if sometimes reports "modify" for properties Azure fills in itself. I haven't seen it yet, and would want practice telling real changes from noise.
- **Autoscaler tuning.** I shortened `scale_down_unneeded` to 3 minutes for the lab. I don't yet have a feel for sensible production values, or for how PodDisruptionBudgets and local storage can stop a node being removed.
- **Writing the Terraform vs Bicep comparison in my own words.** I can explain the differences out loud; the table still needs filling in properly.

## Commands worth remembering

```bash
export ARM_SUBSCRIPTION_ID=$(az account show --query id --output tsv)
terraform init && terraform plan && terraform apply
eval "$(terraform output -raw get_credentials)"
kubelogin convert-kubeconfig -l azurecli
kubectl get nodes -L agentpool,workload
kubectl describe node <node> | grep Taints
kubectl get hpa --watch
kubectl describe pod <pending-pod> | grep -E 'Insufficient cpu|TriggeredScaleUp'
terraform destroy
az bicep build --file main.bicep && az bicep lint --file main.bicep
az deployment group what-if --resource-group <rg> --parameters main.bicepparam
```

## Clean-up and cost

- The AKS cluster was destroyed after each session (`Destroy complete! Resources: 7 destroyed.`), and neither `rg-aks-w12` nor its `MC_` group remains.
- `rg-bicep-w12` was only used for what-if, and has been deleted.
- The registry in `rg-iac-w06` is kept, for next week's pipeline.

## Next week

CD to AKS from GitHub Actions: build the image, push it to ACR and deploy to AKS with OIDC, then tidy the Phase 3 READMEs. Checkpoint C is on Thursday 31 December.

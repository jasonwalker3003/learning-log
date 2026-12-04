# Week 9

## Kubernetes in my own words
- **Control plane:** the "brain" of the cluster: the parts that store what I've asked for and decide what should run where.
- **API server:** the front door. kubectl, the other control plane parts and the nodes all talk to the cluster through it, and it checks every request.
- **etcd:** the cluster's database. It stores the desired and current state of every object.
- **Scheduler:** decides which node each new pod runs on, based on free resources and rules. It decides; it doesn't start anything.
- **Node:** a machine (VM) that runs pods. In kind, a node is a Docker container; on AKS, it's a VM in a scale set.
- **Kubelet:** the agent on every node. It starts the pods the scheduler assigned there, runs their probes, restarts failed containers and reports back.
- **Pod:** the smallest thing Kubernetes runs: one or more containers sharing an IP address. Pods are disposable and replaced, not repaired.

## What I did
- Installed kubectl and kind, created a local cluster from kind-config.yaml, and saw the control plane running as pods in kube-system.
- Worked with pods and deployments: deleted a pod and watched it come back, scaled, rolled out a bad image and undid it, and debugged a crash-looping pod with describe, logs --previous, exec and port-forward.
- Wrote manifests for my Week 8 app: a namespace, a ConfigMap, a Secret created from the command line, MongoDB with a readiness probe and resource requests and limits, Mongo Express, and the app with two replicas behind a Service.
- Used namespaces and service DNS, and saw a LoadBalancer Service stay pending on kind.
- Created an AKS cluster attached to my container registry, deployed the same manifests, exposed the app with a LoadBalancer limited to my IP, looked at the MC_ resource group, and deleted it all.

## What clicked
- Kubernetes is declarative: I say what I want, and controllers keep putting reality back to it, like Terraform but continuously.
- A Service finds pods by label, so pods can be replaced freely behind one stable name.
- kubectl apply is safe to repeat, so manifests in Git are the source of truth.
- A Secret is only base64-encoded, so it never goes in Git; I create it in each cluster.
- The same manifests ran on kind and AKS. Only the image address changed.
- AKS pulls from my private registry with the kubelet's managed identity and AcrPull, and loadBalancerSourceRanges becomes an NSG rule.
- requests are what the scheduler reserves; limits cap what a container may use.

## What didn't
- A practice file from Tuesday, web.yaml, was left in the repo folder untracked. It wasn't one of the lab's manifests, so I deleted it rather than commit it.

# Week 13: CD to AKS from GitHub Actions (29–31 Dec 2026)

Phase 3, Kubernetes and AKS. The last week of the plan, and a light week (Monday and Friday are bank holidays). Repo: [aks-terraform-cicd](https://github.com/jasonwalker3003/aks-terraform-cicd)

## What I did

- **Tuesday, the app, the checks and the pipeline's identity.** Brought the app and its Helm chart into `aks-terraform-cicd`, so one commit describes everything that gets deployed, and made the page print the commit it was built from. Added `check.yml`: every pull request builds the image and lints the chart, with no Azure access. Created the pipeline's Entra app with one federated credential, whose subject is only the `production` environment, using the ID-format subject (owner and repo IDs) first time. Created the `production` environment on GitHub, with me as required reviewer and `main` as the only allowed branch. Gave the identity three roles in Terraform (`cicd.tf`): AcrPush, Cluster User, and RBAC Writer on the `demo` namespace only.
- **Wednesday, deploy to AKS.** Applied (10 resources), wrote `deploy.yml`, and as the admin created the `demo` namespace and MongoDB secret, because the pipeline isn't allowed to. The first deploy waited for my approval, then built the image tagged with the commit ID, pushed it to ACR, ran `helm upgrade --install` and checked that the live page showed that commit. Then shipped a change through the whole loop (branch, PR check, merge, approve, deploy, verify) without running `docker push` or `kubectl apply` myself. Helm history showed revision 2, and the visit count carried on because MongoDB kept its disk. Destroyed it all.
- **Thursday, tidied the Phase 3 repos.** Added the pipeline diagram (Mermaid) and a screenshot of the green run to the `aks-terraform-cicd` README, filled in the Terraform vs Bicep table, completed the `docker-node-mongo` README (including the Trivy check), and linked `k8s-aks-labs` to `aks-terraform-cicd`.

## What clicked

- **The pull request check gets no Azure access.** It only proves the build and the chart. If it could sign in, anyone able to edit a workflow in a branch could use that identity.
- **Two locks on the pipeline's identity.** Entra only trusts a token whose subject is `...:environment:production`, and GitHub only lets `main` use that environment, after my approval. A workflow on another branch can't get the right token.
- **The environment's name matters.** The federated credential, the approval and the branch rule all hang off the name `production`. Renaming it would break sign-in with the same AADSTS700213 error I fixed in Week 6.
- **Least privilege for a pipeline:** push images, find the cluster, change one namespace. It can't create namespaces, read the database password, or touch other namespaces or the nodes. The platform owner (me as admin) sets up the namespace; the pipeline only deploys into it.
- **Tag images with the commit ID, never `latest`.** Every image is unique and kept in ACR, so I always know what's running and can go back to it, and Kubernetes always sees a change to roll out.
- **Verify after deploying.** The last step asks the app which commit it's serving. "The deploy was green but users see the old version" is a common real fault, and this turns it into a yes/no check.

## What didn't click (yet)

- **Rollback in the pipeline itself.** Helm's `--atomic` rolls back a failed release, but I'd like to see a pipeline that rolls back automatically after a *health* check fails post-deploy, and how teams combine that with canary or blue-green releases.
- **Promotion between environments.** I only have `production`. I'd want to build the image once and promote the same digest through dev, test and prod, with a different approval at each stage, rather than rebuilding per environment.
- **Secrets the app needs.** The MongoDB password is created by hand in the namespace. The next step would be the Key Vault CSI driver or Workload Identity, so the cluster fetches it from Key Vault itself.

## Clean-up and cost

- `terraform destroy` removed all 10 resources, and neither `rg-aks-w12` nor its `MC_` group remains. No lab clusters are running.
- The registry in `rg-iac-w06` and the Key Vault are kept.

## Since October: what I can do now that I couldn't then

In October I was learning `ls`, `chmod` and my first `git push`, and pushing a branch felt like an achievement. Now I can:

- **Work in Linux day to day:** files, permissions, processes, networking (`ss`, `dig`, `curl`), SSH keys, and bash scripts with exit codes, `set -euo pipefail` and dry runs.
- **Use Git like a team does:** branches, pull requests, rulesets with required checks, and fixing my own mistakes with `restore`, `revert` and `reset`. I also learned the hard way that pushing isn't the same as opening a PR.
- **Build Azure infrastructure as code** in Terraform (modules, remote state with locking, separate environments, drift detection, `moved` blocks) and in Bicep (modules, `.bicepparam`, what-if), and explain when I'd pick each.
- **Run CI/CD pipelines that need no stored passwords:** GitHub Actions and Azure DevOps signing in with OIDC (workload identity federation), plan/lint/Checkov checks on pull requests, and approvals before production.
- **Package apps in containers** with small, non-root images, and scan them in CI with Trivy. And I can read the Target column to fix the right thing.
- **Run Kubernetes locally and on AKS:** Deployments, Services, ingress and Gateway API, persistent storage, Helm charts and Helmfile, RBAC, Pod Security, autoscaling pods and nodes, and AKS with Entra ID sign-in and ACR pulls through managed identity.
- **Ship a change end to end:** commit, check, approve, build, push, deploy to AKS, and prove the new version is live, without touching the cluster by hand.
- **Troubleshoot methodically**, from DNS failures in cloud-init to stale state locks and mismatched federated credentials, and write down what went wrong so I recognise it next time.

That's Checkpoint C: three phases of labs, and repos I can point an interviewer at.

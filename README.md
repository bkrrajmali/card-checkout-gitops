# card-checkout-gitops

What runs where. Argo CD reads this repo and makes the EKS cluster match it.

| Repo | Holds |
|---|---|
| [card-checkout-infra](https://github.com/bkrrajmali/card-checkout-infra) | Terraform: VPC, EKS, RDS, ECR and the GitHub roles in AWS |
| [card-checkout-app](https://github.com/bkrrajmali/card-checkout-app) | The five microservices and the database SQL |
| **card-checkout-gitops** (this one) | Helm chart, settings and version per environment, Argo CD |

## Layout

```
charts/service/            one Helm chart for all five services
services/<service>.yaml    settings that are the same in every environment
environments/<env>/        replicas, namespace and shared settings of one environment
releases/<env>/            which version runs; written by the pipelines, not by hand
argocd/                    project, ApplicationSets, install values and roles
.github/                   Promote and Validate workflows, CODEOWNERS
```

`releases/` appears with the first release. Settings combine in this order, and later files win: chart defaults, service, environment, release.

## The flow

| Step | What happens | Who approves |
|---|---|---|
| dev | The app pipeline commits the new version here; Argo CD deploys it and runs a smoke test | Nobody |
| staging | Run **Actions > Promote**. It opens a pull request; merging it deploys | A reviewer, on the pull request |
| prod | Run **Promote** again. Merging only marks the app OutOfSync | A reviewer, on the pull request |
| prod sync | Press **Sync** on `<service>-prod` in Argo CD | The release manager, in Argo CD |

The same image moves through all three. **Rollback:** revert the release commit with a pull request; for prod, press Sync after merging. Database changes are not rolled back.

## GitHub settings

**Ruleset on `main`:** require a pull request with 1 approval and review from Code Owners, and the `validate` status check. The GitHub App below goes on the bypass list, so the app pipeline can write dev versions. That bypass covers the whole repo, but prod still needs a manual Sync.

**GitHub App:** gives the pipelines write access here. It needs **Contents: write** and **Pull requests: write**, and is installed on this repo only. This repo uses it through the variables `GITOPS_APP_CLIENT_ID` and `APP_REPO` (`card-checkout-app`), and the secret `GITOPS_APP_PRIVATE_KEY`.

## When the cluster exists

1. Replace `RDS_ENDPOINT` in the three `environments/<env>/platform/platform.yaml` files, through a pull request.
2. Install Argo CD and point it at this repo:

```bash
helm repo add argo https://argoproj.github.io/argo-helm && helm repo update
helm install argocd argo/argo-cd --version 10.20.14 -n argocd --create-namespace \
  -f argocd/install-values.yaml --wait
kubectl apply -f argocd/project.yaml -f argocd/applicationsets.yaml
```

This repo is public, so Argo CD needs no key to read it. Sync `platform-prod` once by hand to create the prod namespace.

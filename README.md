# RbIdentityServer External GitOps Bootstrap Kit

> **One-Time Bootstrap Directory**: Push the contents of `gitops-bootstrap/` into your dedicated external GitOps repository (e.g., `github.com/hieupham2010/rb-gitops`), then **delete `gitops-bootstrap/` from `rb-identity-server`** so there is strictly one source of truth with zero manifest drift.

---

## 1. Initialize Your External GitOps Repository

```bash
# 1. Create an empty GitHub repo (e.g. hieupham2010/rb-gitops)
# 2. Copy the contents of gitops-bootstrap/ into a fresh clone:
git clone https://github.com/hieupham2010/rb-gitops.git ../rb-gitops
cp -R gitops-bootstrap/. ../rb-gitops/

# 3. Replace placeholder domains & repo URLs if yours differ:
#    - https://github.com/hieupham2010/rb-gitops.git
#    - id-dev.example.com / id-staging.example.com / id.example.com

cd ../rb-gitops
git add -A
git commit -m "chore: bootstrap rb-identity-server GitOps manifests"
git push -u origin main
```

Then remove `gitops-bootstrap/` from `rb-identity-server`:

```bash
cd ../RbIdentityServer
git rm -r gitops-bootstrap
git commit -m "chore: remove one-time gitops-bootstrap after external repo setup"
```

*(App CI in `.github/workflows/ci.yml` automatically detects the removal and skips the bootstrap check.)*

---

## 2. Configure Branch Protection & Auto-Merge on `rb-gitops`

In **`hieupham2010/rb-gitops` → Settings**:

1. **General → Pull Requests**: Enable **Allow auto-merge** and **Automatically delete head branches**.
2. **Rules / Branch Protection (`main`)**:
   - Require a pull request before merging (no direct pushes to `main`).
   - Require status checks to pass: `Render, Schema-Check & Enforce Digest Pinning`.
   - Require review from **Code Owners** (`.github/CODEOWNERS` enforces human approval on `apps/rb-identity-server/overlays/prod/`, `argocd/`, and `.github/`).
   - Non-`prod` PRs (`dev` and `staging`) are not covered by `CODEOWNERS` and auto-merge immediately once `validate.yml` passes.

---

## 3. Configure GitHub App Auth on `rb-identity-server`

### Recommended: Short-Lived GitHub App Tokens
1. Create a GitHub App (under your account or org) with permissions:
   - **Contents**: Read and write
   - **Pull requests**: Read and write
2. Install the app **only** on `hieupham2010/rb-gitops`.
3. In **`hieupham2010/rb-identity-server` → Settings → Secrets and variables → Actions**:
   - **Variables**:
     - `GITOPS_REPO` = `hieupham2010/rb-gitops`
     - `GITOPS_APP_ID` = `<your-app-id>`
   - **Secrets**:
     - `GITOPS_APP_PRIVATE_KEY` = `<PEM private key>`

### Quick Solo Fallback: Fine-Grained PAT
If bootstrapping solo before creating a GitHub App:
- **Variable**: `GITOPS_REPO` = `hieupham2010/rb-gitops`
- **Secret**: `GITOPS_TOKEN` = fine-grained PAT scoped strictly to `rb-gitops` (`Contents: RW`, `Pull requests: RW`).

---

## 4. Bootstrap ArgoCD on Your Kubernetes Cluster

```bash
# Apply the AppProject first
kubectl apply -f argocd/projects/rb-identity.yaml

# Option A: Manage via App-of-Apps (recommended for multi-service platforms)
kubectl apply -f argocd/applications/app-of-apps.yaml

# Option B: Apply the ApplicationSet directly
kubectl apply -f argocd/applications/rb-identity-server-appset.yaml
```

### Private GHCR Packages & Application Secrets
- If `ghcr.io/hieupham2010/rb-identity-server` is private, create a `ghcr-pull-secret` (via External Secrets Operator or `kubectl create secret docker-registry`) in each namespace and uncomment `imagePullSecrets` in `apps/rb-identity-server/base/deployment.yaml`.
- Never commit secrets to Git. Copy `apps/rb-identity-server/base/external-secret.yaml.example` to `external-secret.yaml` and wire it to your `ClusterSecretStore`.

---

## 5. Day-2 Release & Rollback Workflow

| Action | Trigger | What Happens |
| --- | --- | --- |
| **Deploy to `dev`** | Merge PR to `main` in `rb-identity-server` | `release.yml` builds & attests multi-arch image once (`sha-xxxxxxx@sha256:...`), opens auto-merge PR on `rb-gitops` (`dev`), ArgoCD syncs `identity-dev`. |
| **Release to `staging` & `prod`** | Push SemVer tag `v1.0.0` on a `main` commit | `tag-release.yml` runs `crane tag` on the **exact existing `@sha256` digest** (zero rebuild), opens auto-merge PR for `staging`, and opens a review-gated PR for `prod`. Merging the `prod` PR triggers ArgoCD continuous reconciliation (`prune: true`, `selfHeal: true`). |
| **Manual Promote / Rollback** | Run `promote.yml` (`workflow_dispatch`) or revert PR in `rb-gitops` | Pins target overlay to any verified GHCR digest via GitOps PR. |

---

## 6. Scaling `prod` to High Availability (`replicas >= 2`)

Because Duende signing keys and ASP.NET DataProtection keys default to a `ReadWriteOnce` PVC, `prod` starts at `replicas: 1` with `strategy.type: Recreate`. Once you configure either a `ReadWriteMany` (RWX) `StorageClass` or a database/vault key store, uncomment `components: [../../components/ha]` in `apps/rb-identity-server/overlays/prod/kustomization.yaml` to enable `replicas: 2`, `RollingUpdate`, `PodDisruptionBudget`, and `HorizontalPodAutoscaler`.

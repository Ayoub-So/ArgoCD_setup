# ArgoCD Integration Guide

## Overview

This guide explains how to set up ArgoCD to automatically deploy your Frost App whenever the kube_manifest repository changes.

## Prerequisites

1. **EKS Cluster** - Already running (frost-cluster)
2. **kubectl configured** - Can connect to cluster
3. **Nodes running** - At least 1 node group active

## Step 1: Install ArgoCD on EKS Cluster

```bash
# Create argocd namespace
kubectl create namespace argocd

# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for ArgoCD to be ready
kubectl rollout status deployment/argocd-server -n argocd --timeout=300s
kubectl rollout status deployment/argocd-application-controller -n argocd --timeout=300s
```

## Step 2: Get ArgoCD Admin Password

```bash
# Get initial admin password (base64 encoded)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

# Save this password for login
```

## Step 3: Access ArgoCD UI

Option A: **Port Forward**
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Visit: https://localhost:8080
# Username: admin
# Password: (from Step 2)
```

Option B: **LoadBalancer** (for EKS)
```bash
# Patch service to use LoadBalancer
kubectl patch svc argocd-server -n argocd -p '{"spec":{"type":"LoadBalancer"}}'

# Get external IP
kubectl get svc -n argocd argocd-server
# Visit: https://<EXTERNAL-IP>
```

## Step 4: Deploy the Application

Apply the ArgoCD Application manifest:

```bash
# From the kube_manifest repository
kubectl apply -f argocd-application.yaml
```

Or apply directly:

```bash
kubectl apply -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: frost-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Ayoub-So/kube_manifest.git
    targetRevision: main
    path: .
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
EOF
```

## Step 5: Verify Application Setup

```bash
# Check ArgoCD Application status
kubectl get application -n argocd
kubectl describe application frost-app -n argocd

# Check deployment status
kubectl get deployments
kubectl get pods

# Monitor ArgoCD logs
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-application-controller -f
```

## How It Works

```
1. You push code to main branch
   ↓
2. GitHub Actions builds Docker image
   ↓
3. Image pushed to ECR
   ↓
4. GitHub Actions updates kube_manifest/deployment.yaml with new image
   ↓
5. Push to kube_manifest repository
   ↓
6. ArgoCD detects change (polls every 3 minutes by default)
   ↓
7. ArgoCD creates/updates Kubernetes resources
   ↓
8. App automatically deploys!
```

## ArgoCD CLI (Optional)

```bash
# Download ArgoCD CLI
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd
sudo mv argocd /usr/local/bin/

# Login
argocd login <ARGOCD_SERVER> --username admin

# Get app status
argocd app get frost-app

# Manual sync (if not using auto-sync)
argocd app sync frost-app

# Logs
argocd app logs frost-app
```

## Manifest Configuration Explained

### Automatic Sync Options

```yaml
syncPolicy:
  automated:
    prune: true        # ✅ Delete resources removed from Git
    selfHeal: true     # ✅ Auto-sync if cluster drifts
    allowEmpty: false  # ❌ Don't delete all if repo is empty
```

**What happens:**
- Every 3 minutes, ArgoCD checks the repository
- If deployment.yaml changed, it updates Kubernetes
- `prune: true` means old pods are deleted
- `selfHeal: true` means manual kubectl changes are reverted

### Retry Policy

```yaml
retry:
  limit: 5                    # Try up to 5 times
  backoff:
    duration: 5s              # Wait 5s first
    factor: 2                 # Double wait each time: 5s, 10s, 20s, 40s, 80s
    maxDuration: 3m           # Max wait is 3 minutes
```

## Troubleshooting

### ArgoCD can't access repository

```bash
# Connect repository with credentials
kubectl create secret generic argocd-github-creds \
  --from-literal=username=<GITHUB_USERNAME> \
  --from-literal=password=<GITHUB_TOKEN> \
  -n argocd

# Or use SSH key
kubectl create secret generic argocd-repo-creds \
  --from-file=ssh-privatekey=~/.ssh/id_rsa \
  -n argocd
```

### Application stuck in "Unknown" status

```bash
# Check ArgoCD controller logs
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-application-controller

# Restart controller
kubectl rollout restart deployment/argocd-application-controller -n argocd
```

### Manual sync

```bash
# If auto-sync not working, manually sync:
kubectl rollout restart deployment/argocd-application-controller -n argocd

# Or via UI: Click Sync button on Application
```

### Check deployment is live

```bash
# Get external IP of your app
kubectl get svc frost-app

# Test the app
curl http://<EXTERNAL-IP>/health
```

## Next Steps

1. ✅ Install ArgoCD on cluster
2. ✅ Deploy the Application resource
3. ✅ Monitor changes in ArgoCD UI
4. ✅ Push code to test automated deployment

Your complete CI/CD pipeline is now:
```
GitHub Actions → ECR → kube_manifest → ArgoCD → EKS
```

Happy deploying! 🚀

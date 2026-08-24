# Online Boutique — GitOps

[![Pipeline Status](https://img.shields.io/badge/pipeline-passing-brightgreen)](#)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](#license)
[![ArgoCD](https://img.shields.io/badge/GitOps-ArgoCD-orange)](#)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28%2B-326ce5)](#)

A GitOps-driven deployment pipeline for the **Online Boutique** microservices
demo application, secured end-to-end with DevSecOps practices — automated
scanning, policy enforcement, and continuous delivery via Kubernetes manifests
managed declaratively in Git.

This repository is the **single source of truth** for the desired state of
the cluster. Any change merged here is automatically reconciled into the
target environment by the GitOps controller (ArgoCD/Flux) — no manual
`kubectl apply` required.

---

## Table of Contents

- [Architecture](#architecture)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [GitOps Workflow](#gitops-workflow)
- [Security & DevSecOps](#security--devsecops)
- [CI/CD Pipeline](#cicd-pipeline)
- [Environments](#environments)
- [Monitoring & Observability](#monitoring--observability)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Architecture

The **Online Boutique** app is a cloud-native microservices demo consisting
of 11 independent services communicating over gRPC, deployed to Kubernetes
and reconciled continuously via GitOps.

```
┌─────────────┐      push       ┌──────────────┐     sync/reconcile    ┌─────────────┐
│  Developer  │ ───────────────▶│  Git Repo    │ ─────────────────────▶│  ArgoCD /   │
│  (feature   │                 │ (this repo)  │                       │  Flux       │
│   branch)   │                 └──────────────┘                       └──────┬──────┘
└─────────────┘                        │                                      │
                                        │ CI: build, scan, push image          │ apply
                                        ▼                                      ▼
                                ┌──────────────┐                       ┌─────────────┐
                                │  Container    │                      │ Kubernetes  │
                                │  Registry     │                      │  Cluster    │
                                └──────────────┘                       └─────────────┘
```

**Core services:** `frontend`, `cartservice`, `productcatalogservice`,
`currencyservice`, `paymentservice`, `shippingservice`, `emailservice`,
`checkoutservice`, `recommendationservice`, `adservice`, `loadgenerator`.

---

## Repository Structure

```
online-boutique-gitops/
├── apps/                      # ArgoCD/Flux Application definitions
│   ├── dev/
│   ├── staging/
│   └── production/
├── manifests/                 # Raw Kubernetes manifests / Helm charts
│   ├── base/                  # Kustomize base resources
│   └── overlays/
│       ├── dev/
│       ├── staging/
│       └── production/
├── helm/                      # Helm charts (if applicable)
│   └── online-boutique/
├── policies/                  # OPA/Gatekeeper, Kyverno security policies
├── pipelines/                 # CI pipeline definitions (GitLab CI, GitHub Actions)
│   └── .gitlab-ci.yml
├── scripts/                   # Helper automation scripts
├── docs/                      # Architecture diagrams, runbooks
└── README.md
```

> **Note:** Adjust this tree to match your actual folder layout — update this
> section once the repo structure is finalized.

---

## Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| [kubectl](https://kubernetes.io/docs/tasks/tools/) | ≥ 1.28 | Cluster interaction |
| [Helm](https://helm.sh/) | ≥ 3.12 | Package management |
| [ArgoCD CLI](https://argo-cd.readthedocs.io/en/stable/cli_installation/) or [Flux CLI](https://fluxcd.io/flux/installation/) | latest | GitOps sync |
| [Kustomize](https://kustomize.io/) | ≥ 5.0 | Manifest overlays |
| Docker / Podman | latest | Local image builds |
| A running Kubernetes cluster | — | GKE, EKS, AKS, or local (kind/minikube) |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://gitlab.com/<your-namespace>/online-boutique-gitops.git
cd online-boutique-gitops
```

### 2. Bootstrap the GitOps controller

```bash
# ArgoCD example
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 3. Point ArgoCD/Flux at this repository

```bash
argocd app create online-boutique \
  --repo https://gitlab.com/<your-namespace>/online-boutique-gitops.git \
  --path manifests/overlays/dev \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace online-boutique \
  --sync-policy automated
```

### 4. Verify the sync

```bash
argocd app get online-boutique
kubectl get pods -n online-boutique
```

---

## GitOps Workflow

1. Create a feature branch from `develop`.
2. Modify manifests/Helm values under the appropriate `overlays/<env>` path.
3. Open a Merge Request — CI automatically lints, validates, and scans changes.
4. On approval and merge, the GitOps controller detects the diff and
   reconciles the cluster automatically.
5. Promote changes across environments (`dev` → `staging` → `production`) by
   merging into the corresponding environment branch or updating the target
   overlay path.

```
feature/* ──MR──▶ develop ──promote──▶ staging ──promote──▶ main (production)
```

---

## Security & DevSecOps

This pipeline embeds security at every stage ("shift-left"):

- **Static Application Security Testing (SAST)** on source code changes.
- **Container image scanning** (e.g., Trivy/Grype) before pushing to the registry.
- **Software Composition Analysis (SCA)** for dependency vulnerabilities.
- **Kubernetes manifest scanning** (e.g., kube-linter, Checkov) to catch
  misconfigurations before deployment.
- **Policy-as-Code** enforcement via OPA/Gatekeeper or Kyverno (e.g., no
  privileged containers, mandatory resource limits, disallowed `latest` tags).
- **Secrets management** via Sealed Secrets / External Secrets Operator —
  **no plaintext secrets are ever committed to this repository.**
- **Image signing & verification** (e.g., Cosign) to ensure supply-chain integrity.

> ⚠️ **Never commit credentials, tokens, kubeconfig files, or `.env` files.**
> See [`.gitignore`](.gitignore) for excluded patterns.

---

## CI/CD Pipeline

Defined in [`.gitlab-ci.yml`](.gitlab-ci.yml), the pipeline runs the
following stages on every push/MR:

| Stage | Description |
|---|---|
| `lint` | YAML/Helm lint, `kubeval`/`kubeconform` schema validation |
| `sast` | Static code analysis |
| `build` | Build & tag container images |
| `scan` | Container + dependency vulnerability scanning |
| `push` | Push signed images to the container registry |
| `deploy` | Update manifest/Helm values and let GitOps reconcile |

---

## Environments

| Environment | Branch / Path | Cluster | Sync Policy |
|---|---|---|---|
| Development | `manifests/overlays/dev` | `dev-cluster` | Automated |
| Staging | `manifests/overlays/staging` | `staging-cluster` | Automated |
| Production | `manifests/overlays/production` | `prod-cluster` | Manual approval |

---

## Monitoring & Observability

- **Metrics:** Prometheus + Grafana dashboards
- **Logging:** Loki / EFK stack
- **Tracing:** OpenTelemetry / Jaeger
- **GitOps health:** ArgoCD UI / Flux notifications to Slack

---

## Troubleshooting

<details>
<summary>App stuck in <code>OutOfSync</code></summary>

```bash
argocd app diff online-boutique
argocd app sync online-boutique --force
```
</details>

<details>
<summary>Pods in <code>CrashLoopBackOff</code></summary>

```bash
kubectl logs <pod-name> -n online-boutique --previous
kubectl describe pod <pod-name> -n online-boutique
```
</details>

---

## Contributing

1. Fork the repo and create your branch: `git checkout -b feature/my-change`
2. Commit your changes with clear messages.
3. Ensure CI passes (lint, scan, validate).
4. Open a Merge Request against `develop`.

Please review [`CONTRIBUTING.md`](CONTRIBUTING.md) (if present) for detailed
guidelines and coding standards.

---

## License

This project is based on Google's [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo)
demo application and is distributed under the [Apache License 2.0](LICENSE).

---

## Maintainers

| Name | Role | Contact |
|---|---|---|
| — | DevSecOps Lead | — |

> Maintained as part of an internal DevSecOps GitOps reference implementation.

# Devops3 — CI/CD with GitOps on AWS EKS

End-to-end CI/CD pipeline that builds a containerized app, pushes it to ECR, and deploys it to an EKS cluster using GitOps with ArgoCD — fully automated from `git push` to a live URL.

## Architecture

```mermaid
flowchart TD
    A[Developer push] --> B[GitHub: Devops3<br/>code repo]
    B -->|Webhook| C[Jenkins: code-repository job<br/>Build Docker image]
    C --> D[(ECR<br/>aradhana-cicd)]
    C -->|Triggers with DOCKERTAG| E[Jenkins: update-manifest job<br/>sed updates image tag]
    E -->|git commit + push| F[GitHub: kubernetes-manifest<br/>Deployment / Service / Ingress]
    F -->|Detects change| G[ArgoCD<br/>Auto-sync]
    G --> H[EKS cluster: dev-cluster]
    H --> I[AWS Load Balancer Controller]
    I --> J[Application Load Balancer]
    J --> K[Route 53 DNS]
    K --> L[dev.xyzsit.xyz]

    style A fill:#f1efe8,stroke:#5f5e5a
    style B fill:#faece7,stroke:#993c1d
    style F fill:#faece7,stroke:#993c1d
    style C fill:#eeedfe,stroke:#534ab7
    style E fill:#eeedfe,stroke:#534ab7
    style D fill:#faeeda,stroke:#854f0b
    style G fill:#e1f5ee,stroke:#0f6e56
    style H fill:#eaf3de,stroke:#3b6d11
    style I fill:#eaf3de,stroke:#3b6d11
    style J fill:#e6f1fb,stroke:#185fa5
    style K fill:#e6f1fb,stroke:#185fa5
    style L fill:#f1efe8,stroke:#5f5e5a
```

## How it works

1. **Code push** — Developer pushes application code to the `Devops3` GitHub repo.
2. **Webhook trigger** — GitHub webhook instantly notifies Jenkins (no polling delay).
3. **Build & push** — Jenkins `code-repository` job builds the Docker image and pushes it to Amazon ECR, tagged with the Jenkins build number.
4. **Manifest update** — The same job triggers a second Jenkins job (`update-manifest`), passing the new image tag as a parameter.
5. **GitOps commit** — `update-manifest` updates the image reference in the `kubernetes-manifest` repo via `sed`, commits, and pushes.
6. **ArgoCD sync** — ArgoCD watches the manifest repo and automatically syncs any change into the EKS cluster.
7. **Traffic routing** — The AWS Load Balancer Controller provisions/updates an ALB from the Ingress resource. Route 53 resolves the custom domain to the ALB.
8. **Live** — Users hit `dev.xyzsit.xyz` and get the latest deployed version, with zero manual deployment steps.

## Tech stack

| Layer | Tool |
|---|---|
| Source control | GitHub (two repos: app code, K8s manifests) |
| CI | Jenkins (Pipeline as code, Groovy) |
| Container registry | Amazon ECR |
| Orchestration | Amazon EKS (Kubernetes 1.36) |
| GitOps / CD | ArgoCD |
| Ingress | AWS Load Balancer Controller (ALB) |
| DNS / TLS | Route 53 + AWS Certificate Manager |
| IaC | eksctl |

## Repository structure

- **[Devops3](https://github.com/Aradhana-Mohanty2000/Devops3)** *(this repo)* — Application source code + Jenkins pipeline for build/push.
- **[kubernetes-manifest](https://github.com/Aradhana-Mohanty2000/kubernetes-manifest)** — Kubernetes YAML manifests (Deployment, Service, Ingress), watched by ArgoCD.

## Key design decisions

- **Two-repo separation**: App code and deployment manifests live in separate repos so ArgoCD only ever watches the manifest repo — code changes never trigger unrelated cluster syncs, and manifest changes stay auditable independent of app history.
- **GitOps over direct `kubectl apply`**: All cluster state changes flow through Git, giving a full audit trail and easy rollback via `git revert`.
- **Automatic image tagging**: Each Jenkins build number becomes the Docker tag, so every deployed version is traceable back to its exact build and commit.

## Live demo

- App: `https://dev.xyzsit.xyz`
- ArgoCD dashboard: `https://argocd.xyzsit.xyz`

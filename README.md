# Foodista: CI/CD and GitOps Pipeline for a Static Website

A DevOps lab project that takes a static website to Kubernetes using Jenkins, SonarQube, Docker Hub and Argo CD.

```mermaid
flowchart LR
    A[GitHub] --> B[Jenkins] --> C[SonarQube] --> D[Docker build] --> E[Docker Hub] --> F[Image tag updated in Git] --> G[Argo CD] --> H[Kubernetes: 2 Nginx pods]
```

## Pipeline stages

1. Checkout the source code.
2. Analyse it with SonarQube.
3. Build the image and push it to Docker Hub.
4. Write the new image tag to `k8s/deployment.yaml` and push to Git.

## Setup

You need Jenkins with Docker and the SonarQube Scanner plugin, a SonarQube server, a Docker Hub account and a Kubernetes cluster with Argo CD.

| Jenkins item | Name |
|---|---|
| Docker Hub credentials | `docker-cred` |
| GitHub username and token | `github-cred` |
| SonarQube server | `sonarqube-env` |
| SonarQube scanner | `sonarqube-scanner` |

```bash
kubectl apply -f argocd/application.yaml
kubectl get pods,svc -n production
kubectl port-forward svc/foodista-service 8081:80 -n production
```

Open `http://localhost:8081`.

## Result

![Argo CD application view](argocd%20foodista%20output.jpeg)

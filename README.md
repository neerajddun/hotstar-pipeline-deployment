# Hotstar Clone: CI/CD with Jenkins and Argo CD on EKS

A React app served by nginx, deployed to AWS EKS with a Jenkins CI pipeline and Argo CD GitOps. Built for learning; not affiliated with Disney+ Hotstar.

## Flow

Git push → Jenkins (build, test, scan) → image to ECR → Jenkins commits the new tag to `k8s/deployment.yaml` → Argo CD syncs to EKS.

## Pipeline stages

`npm ci` · Unit test · Build · SonarQube scan · Docker build · OWASP Dependency-Check · Trivy image scan · Push to ECR · Update GitOps manifest

## Stack

React, nginx, Docker, Jenkins, SonarQube, Trivy, OWASP Dependency-Check, AWS ECR and EKS, Argo CD

## Repo layout

- `src/`, `public/`: application code
- `Dockerfile`, `Jenkinsfile`: image and pipeline
- `k8s/`: Deployment and Service, watched by Argo CD

## Run it

    kubectl port-forward svc/hotstar-service -n myapp 8089:8080

Then open `http://localhost:8089`.

## Screenshots

![Jenkins pipeline](docs/images/jenkins-pipeline.png)
![Argo CD](docs/images/argocd.png)
![Application](docs/images/app.png)

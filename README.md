# AWS Multi-Region IaC & CI/CD Pipeline

A reference architecture for deploying containerized Java/Spring Boot microservices across multiple AWS regions with Infrastructure as Code (IaC), automated CI/CD, and centralized observability.

## Key Features
- **Multi-Region High Availability:** Active-active / active-passive regional topology with isolated VPC networking and cross-region disaster recovery.
- **Containerized Workloads:** Dockerized application packaging with container registry (ECR) storage and Kubernetes/ECS orchestration (`deployment.yaml`).
- **Automated CI/CD:** End-to-end build, test, staging, manual approval gate, and production deployment via AWS CodePipeline and CodeBuild (`buildspec.yml`).
- **Cross-Region Source Replication:** Replicated repository mirrors across regions to minimize deployment latency.
- **Observability:** CloudWatch metrics, log aggregation, and SNS alerting for infrastructure and application health.

## Tech Stack
- **Cloud:** AWS (CodePipeline, CodeBuild, ECR, ECS/EKS, CloudWatch, SNS)
- **Application:** Java, Spring Boot, Maven
- **Containers & Orchestration:** Docker, Kubernetes

## Repository Structure
```text
├── app/       # Java/Maven service, Dockerfile, buildspec.yml, deployment.yaml
├── demo/      # Supporting demo build configuration
└── docs/      # Local reference documentation
```

## Getting Started
1. Build and test the application locally:
   ```bash
   cd app
   ./mvnw clean package
   ```
2. Build the container image:
   ```bash
   docker build -t multiregion-app:latest .
   ```
3. Configure your AWS CodeBuild/CodePipeline environment using `app/buildspec.yml` and deploy manifests via `app/deployment.yaml`.

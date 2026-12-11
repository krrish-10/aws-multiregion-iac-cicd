# AWS Multi-Region IaC & CI/CD Architecture

## Overview
Enterprise-grade AWS multi-region deployment architecture implementing Infrastructure as Code (IaC), containerized workloads, automated CI/CD pipelines with manual approval gates, cross-region source replication, and continuous monitoring.

## Problem Statement & Requirements
1. **Infrastructure as Code (IaC):** Provision repeatable environments across accounts/customers using declarative templates.
2. **Multi-Region High Availability & DR:** Run workloads across two AWS regions with proper VPC/networking setup.
3. **Containerization & Orchestration:** Package applications as Docker images stored in a container registry (ECR) and managed via container orchestration (ECS/EKS).
4. **Automated CI/CD Pipeline:** End-to-end pipeline (`Source -> Build -> Stage -> Manual Approval -> Production`) using AWS CodePipeline / CodeBuild (`buildspec.yml`).
5. **Cross-Region Source Replication:** Replicate source repositories across regions to reduce latency and ensure regional resilience.
6. **Monitoring & Alerting:** Continuous infrastructure and application monitoring with automated notifications (CloudWatch + SNS).

## Repository Structure
- `app/` — Java/Maven application with `Dockerfile`, `buildspec.yml`, and Kubernetes `deployment.yaml`.
- `demo/` — Supporting demo configuration and scripts.
- `docs/` — Local reference documentation (`.docx` files are excluded from Git via `.gitignore`).

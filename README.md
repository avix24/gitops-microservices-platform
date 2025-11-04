# GitOps Microservices Platform

![Kubernetes](https://img.shields.io/badge/kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![ArgoCD](https://img.shields.io/badge/argocd-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Docker](https://img.shields.io/badge/docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

## 🎯 Project Overview

A production-ready GitOps platform demonstrating modern DevOps practices for automated deployment of microservices to Kubernetes. This project showcases Infrastructure as Code, GitOps workflows, container orchestration, and comprehensive monitoring.

## 🏗️ Architecture

┌─────────────┐ ┌──────────────┐ ┌─────────────┐
│ GitHub │─────▶│ CI/CD │─────▶│ Docker │
│ Repository │ │ Pipeline │ │ Registry │
└─────────────┘ └──────────────┘ └─────────────┘
│ │
│ │
▼ ▼
┌──────────────┐ ┌─────────────┐
│ ArgoCD │◀─────│ Kubernetes │
│ (GitOps) │ │ Cluster │
└──────────────┘ └─────────────┘
│ │
└──────────┬───────────┘
│
▼
┌─────────────────┐
│ Prometheus + │
│ Grafana │
└─────────────────┘


##  Features

- ✅ **Infrastructure as Code**: Terraform for provisioning Kubernetes cluster
- ✅ **GitOps Deployment**: ArgoCD for automated sync from Git to cluster
- ✅ **Container Orchestration**: Kubernetes with auto-scaling (HPA)
- ✅ **Package Management**: Helm charts for application templating
- ✅ **CI/CD Pipeline**: GitHub Actions for automated build and test
- ✅ **Monitoring**: Prometheus and Grafana for metrics and dashboards
- ✅ **High Availability**: Multi-replica deployments with health checks
- ✅ **Zero Downtime**: Rolling updates and readiness probes

##  Technology Stack

| Category | Technology |
|----------|-----------|
| **Infrastructure** | Terraform, AWS EC2/K3s |
| **Orchestration** | Kubernetes, Helm |
| **GitOps** | ArgoCD |
| **CI/CD** | GitHub Actions |
| **Monitoring** | Prometheus, Grafana |
| **Application** | Python/Flask, Docker |
| **Version Control** | Git, GitHub |

##  Quick Start

### Prerequisites
```bash
- AWS Account (Free Tier eligible)
- Terraform >= 1.0
- kubectl >= 1.24
- helm >= 3.0
- Docker
- Git

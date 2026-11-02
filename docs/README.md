# homelab-DevOps
A local DevOps learning platform for building, testing, and deploying applications in my homelab. In this project I want to practice
- automate hybrid infrastructure architecture design
- host enterprise-level IaC (Infrastructure as Code)
- CI/CD
- GitOps
- observable operations
- extension to Azure

This repository automates a local DevOps learning platform on my home lab infrastructure. Application code is maintained in separate repositories. CI builds and tests versioned container images;
Argo CD synchronizes the local deployment configuration with K3s. A future Azure environment will use the same application artifacts with its own infrastructure and configuration. The project is currently in the planning phase.

## Initial Research & Concept Phase

This repository documents the current planning state, tool selection, and planned architecture for my local homelab setup regarding the DevOps Infrastructure.

## Planned Architecture & Tool Stack

Category | Chosen Tool | Purpose in the Homelab |**Git & CI/CD** | **GitLab (Community Edition)** | Central code hosting, build pipelines, and integrated container registry.
**Infrastructure (IaC)** | **OpenTofu & Ansible** | **OpenTofu** provisions VMs (e.g., on Proxmox).
**Ansible** handles OS configuration, updates, VPN setup, and Docker installation. : Configure operating systems and platform prerequisites.
**Orchestration** | **Kubernetes (K3s)** | A resource-efficient K8s cluster : Run containerized APIs, web apps, and workers locally.
**Continuous Deployment** | **Argo CD** | GitOps operator which continuously synchronizes the cluster live-state with my repository.
**Security & Quality** | **Trivy & SonarQube** | Automated security scanning for Docker images (Trivy) and code quality analysis for C# apps. 
**Network / Access** | **Secure VPN** | Safe, encrypted remote access to the homelab and no open ports to public internet. Provide private access to platform services.
**Secrets** | **SOPS with age initially** | Store encrypted deployment secrets; keep decryption keys outside Git.
**Observability** | **OpenTelemetry, Prometheus, Grafana** | Instrument applications and observe the platform. 

## Project Goal
The goal of this project is to build a **fully local, automated "partially" or "fully" open-source infrastructure** in my homelab. I am using this isolated on-premise environment to learn and implement DevOps practices—including Infrastructure as Code (IaC), CI/CD pipelines, DevSecOps, and GitOps.

## Planned Repository Structure

Note: This repository contains strictly infrastructure and configuration files.
All apps lives in separate, dedicated repositories on github.

```text
homelab-DevOps/
├── README.md
├── docs/               # Decisions, Up-To-Date
├── public/             
   ├── images/          
├── ansible/            # OS configuration - updates, VPN configuration, and base Docker setup
├── opentofu/           # Declarative VM and network provisioning
├── kubernetes/         # Core cluster configurations (Ingress, Cert-Manager, Secrets)
└── argocd/             # Root application configurations ("App of Apps" Pattern)
    ├── apps/           # Definitions pointing to external application repositories
    └── infrastructure/ # Configurations for core platform tools (SonarQube, Grafana, Dashboards)
├── apps/                       # Homelab deployment overlays for external apps
│   ├── banking/overlays/homelab/
│   ├── bfit/overlays/homelab/
│   └── pulse-monitor/overlays/homelab/
├── platform/                   # Shared cluster services and policies
```

## External Application Projects

Applications are maintained in separate GitHub repositories, built using GitLab CI, and automatically deployed into the local K3s cluster via Argo CD:

1. **RevolutReplica-Banking-System-App:** 
   * *Concept:* A fictional banking system built with **ASP.NET Core / C#** which leans on Revoluts Banking App. 
   * *Focus:* Strict validation, structured logging, and demonstrating automated security scans (Trivy) failing the CI pipeline on critical vulnerabilities.
2. **bFit (Personal Fitness Tracker)**
   * *Concept:* My personal fitness and workout tracking application for home and remote.
   * *Focus:* Database integration and stateful data storage within the local cluster.
3. **Homelab-pulse-monitor (Internal Tool):**
   * *Concept:* A **Blazor Server** dashboard fetching live metrics directly from the Proxmox, Docker, and Kubernetes APIs.
   * *Focus:* Clean UI visualization of server load, storage capacity, and container health.

## Step-by-Step Learning Roadmap


## How are the repositories connected?
```mermaid
flowchart LR
    A[App Repo: Code and Tests] --> B[CI: Test, Build, and Scan]
    B --> C[Registry: Versioned Image]
    B --> D[Review of a Deployment Update]
    D --> E[homelab-DevOps: Local Configuration]
    E --> F[Argo CD in the home lab]
    C --> G[K3s: backend or web app]
    F --> G
    C --> H[Azure: same image, custom configuration]
    I[cloud-platform: Azure configuration] --> H
```

## Further Expansion

- **Reproducibility:** Set up a fresh environment based on documented prerequisites and document the manual steps.
- **Reliability:** Practice restores and node failures before claiming high availability.
- **Release Quality:** Scan limits, smoke tests, and rollback procedures; later, SBOM, signatures, and Kyverno.
- **Banking EDA:** Once the posting logic is correct, externalize a notification worker with an outbox and idempotent processing.
- **Measurability:** Derive deployment frequency and throughput from Git/CI/deployment events. Prometheus and Grafana do not provide this automatically.
- **Portability:** Inject configuration and secrets per environment; do not hard-code home lab URLs into the application code.

Every extension is assigned a verifiable purpose. The number of tools and cloud providers is not a measure of success in and of itself.

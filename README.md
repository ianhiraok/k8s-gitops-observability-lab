# ☸️ Kubernetes GitOps & Observability Lab (Kind + ArgoCD + Prometheus/Grafana)

[![Kubernetes GitOps & Observability CI](https://github.com/ianhiraok/k8s-gitops-observability-lab/actions/workflows/k8s-gitops-ci.yml/badge.svg?branch=main)](https://github.com/ianhiraok/k8s-gitops-observability-lab/actions/workflows/k8s-gitops-ci.yml)

Laboratório automatizado de orquestração de contêineres, entrega contínua declarativa (**GitOps**) e **Observabilidade**, validado de ponta a ponta em um cluster Kubernetes multi-node efêmero (**Kind**) dentro do GitHub Actions.

---

## 🎯 Arquitetura & Fluxo GitOps

```mermaid
flowchart LR
    A[Git Push / PR] --> B[Kubeconform Lint]
    B --> C[Cluster Kind Multi-Node]
    C --> D[ArgoCD Controller]
    D -->|Auto-Sync & Self-Heal| E[Namespace: golden-apps]
    C --> F[Helm: kube-prometheus-stack]
    F --> G[Prometheus + Grafana + Alertmanager]
    E --> H[Smoke Test: Non-Root & Probes]
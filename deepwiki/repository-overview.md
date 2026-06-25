# Repository Overview

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/aks-baseline`](https://github.com/rseshi1/aks-baseline)  
**Default branch:** `main`  
**Generated:** 2026-06-25 01:17 UTC

## Executive summary

`aks-baseline` is a **containerized / kubernetes-oriented application**. Based on static analysis of the codebase, it
packages and deploys a containerized workload. This page summarizes *what* the repository does, *why* it exists, and its
*major components*.

- **What it does:** Packages and deploys a containerized workload.
- **Why it exists:** Inferred from repository contents and the README (see
  excerpt below). This is a derived statement — confirm with the maintainers.
- **Major components:** 4 top-level component(s); see
  [Code Structure](code-structure.md).

## Business capabilities

- Define Kubernetes workloads and deploy to a cluster.

## Technology stack

| Layer | Detected technologies |
| --- | --- |
| Languages | Markdown, YAML, JSON, Shell |
| Orchestration | Kubernetes (8 manifests) |

## Major components

| Component (top-level dir) | Files |
| --- | --- |
| `cluster-manifests` | 9 |
| `networking` | 8 |
| `workload` | 5 |
| `contoso-bicycle` | 2 |

## README (`README.md`) excerpt

# Azure Kubernetes Service (AKS) baseline cluster

This reference implementation demonstrates the _recommended starting (baseline) infrastructure architecture_ for a general purpose [AKS cluster](https://azure.microsoft.com/services/kubernetes-service). This implementation and document is meant to guide an interdisciplinary team or multiple distinct teams like networking, security and development through the process of getting this general purpose baseline infrastructure deployed and understanding the components of it.

We walk through the deployment here in a rather _verbose_ method to help you understand each component of this cluster, ideally teaching you about each layer and providing you with the knowledge necessary to apply it to your workload.

## Azure Architecture Center guidance

This project has a companion set of articles that describe challenges, design patterns, and best practices for a secure AKS cluster. You can find this article on the Azure Architecture Center at [Azure Kubernetes Service (AKS) baseline cluster](https://aka.ms/architecture/aks-baseline). If you haven't reviewed it, we suggest you read it as it will give added context to the considerations applied in this implementation. Ultimately, this is the direct implementation of that specific architectural guidance.

## Architecture

**This architecture is infrastructure focused**, more so than on workload. It concentrates on the AKS cluster itself, including concerns with identity, post-deployment configuration, secret management, and network topologies.

The implementation presented here is the _minimum recommended baseline for most AKS clusters_. This implementation integrates with Azure services that will deliver observability, provide a network topology that will support multi-regional growth, and keep the in-cluster traffic secure as well. This architecture should be considered your starting point for pre-production and production stages.

The material here is relatively dense. We strongly encourage you to dedicate time to walk through these instructions, with a mind to learning. We do NOT provide any "one click" deployment here. However, once you've understood the components involved and identified the shared responsibilities between your team and your great organization, it is encouraged that you build suitable, auditable deployment processes around your final infrastructure.

Throughout the reference implementation, you will see reference to _Contoso Bicycle_. They are a fictional small and fast-growing startup that provides online web services to its clientele on the west coast of North America. They have no on-premises data centers and all their containerized line of business applications are now about to be orchestrated by secure, enterprise-ready AKS clusters. You can read more about [their requirements and their IT team composition](./contoso-bicycle/README.md). This narrative provides grounding for some implementation details, naming conventions, etc. You should adapt as you see fit.

Finally, this implementation uses the [ASP.NET Core Docker sample web app](https://github.com/dotnet/dotnet-docker/tree/master/samples/aspnetapp) as an example workload. This workload is purposefully uninteresting, as it is here exclusively to help you experience the baseline infrastructure.

### Core architecture components

#### Azure platform

- AKS v1.25
  - System and User [node pool separation](https://learn.microsoft.com/azure/aks/use-system-pools)
  - [AKS-managed Azure AD](https://learn.microsoft.com/azure/aks/managed-aad)
  - Azure AD-backed Kubernetes RBAC (_local user accounts disabled_)
  - Managed Identities
  - Azure CNI
  - [Azure Monitor for containers](https://learn.microsoft.com/azure/azure-monitor/insights/container-insights-overview)
- Azure Virtual Networks (hub-spoke)
  - Azure Firewall managed egress
- Azure Application Gateway (WAF)
- AKS-managed Internal Load Balancers

#### In-cluster OSS components

- [Azure Workload Identity](htt

_…(truncated; see full README)_


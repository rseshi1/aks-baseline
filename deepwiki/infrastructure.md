# Infrastructure

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/aks-baseline`](https://github.com/rseshi1/aks-baseline)  
**Default branch:** `main`  
**Generated:** 2026-06-25 01:17 UTC

## Infrastructure-as-Code

_No Terraform detected._

## Kubernetes

- `cluster-manifests/a0008/ingress-network-policy.yaml`
- `cluster-manifests/a0008/ns-a0008.yaml`
- `cluster-manifests/kube-system/container-azm-ms-agentconfig.yaml`
- `cluster-manifests/cluster-baseline-settings/kured.yaml`
- `cluster-manifests/cluster-baseline-settings/ns-cluster-baseline-settings.yaml`
- `workload/aspnetapp.yaml`
- `workload/kustomization.yaml`
- `workload/traefik.yaml`

## Containers

_No container definitions detected._

## Configuration files

- `.gitignore`

## Topology

```mermaid
graph TD
    Dev["Developer"] --> Repo["Git repository"]
    Repo --> K8s["Kubernetes cluster"]
```

# Code Structure

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/aks-baseline`](https://github.com/rseshi1/aks-baseline)  
**Default branch:** `main`  
**Generated:** 2026-06-25 01:17 UTC

## Directory layout

```text
aks-baseline/
  .gitignore
  01-prerequisites.md
  02-ca-certificates.md
  03-aad.md
  04-networking.md
  05-bootstrap-prep.md
  06-aks-cluster.md
  07-bootstrap-validation.md
  08-workload-prerequisites.md
  09-secret-management-and-ingress-controller.md
  10-workload.md
  11-validation.md
  12-cleanup.md
  CONTRIBUTING.md
  LICENSE.md
  README.md
  acr-stamp.bicep
  azuredeploy.parameters.prod.json
  cluster-manifests/
    README.md
    a0008/
      ingress-network-policy.yaml
      ns-a0008.yaml
      rbac.yaml
    cluster-baseline-settings/
      kured.yaml
      ns-cluster-baseline-settings.yaml
      rbac.yaml
    cluster-rbac.yaml
    kube-system/
      container-azm-ms-agentconfig.yaml
  cluster-stamp.bicep
  contoso-bicycle/
    README.md
    contoso-teams.svg
  nested_EnsureClusterIdentityHasRbacToSelfManagedResources.bicep
  nested_EnsureClusterUserAssignedHasRbacToManageVMSS.bicep
  nested_K8sCustomIngressTlsHostsHaveDefinedDomainSuffix.bicep
  networking/
    README.md
    architecture.drawio
    hub-default.bicep
    hub-regionA.bicep
    network-topology.drawio
    spoke-BU0001A0008.bicep
    topology.md
    virtualNetworkPeering.bicep
  saveenv.sh
  workload/
    aspnetapp-ingress-patch.yaml
    aspnetapp.yaml
    kustomization.yaml
    readme.md
    traefik.yaml
```

## File type distribution

| Extension | Files | Lines |
| --- | --- | --- |
| .md | 20 | 1561 |
| .yaml | 12 | 961 |
| .bicep | 9 | 0 |
| .drawio | 2 | 0 |
| .sh | 1 | 15 |
| (none) | 1 | 0 |
| .json | 1 | 36 |
| .svg | 1 | 0 |

## Entry points

_No conventional entry point (main/app/index/server) detected. This may be a library, a notebook collection, or a documentation repo._

## Largest files

| File | Size |
| --- | --- |
| `cluster-stamp.bicep` | 76 KB |
| `contoso-bicycle/contoso-teams.svg` | 22 KB |
| `networking/hub-regionA.bicep` | 22 KB |
| `networking/architecture.drawio` | 21 KB |
| `networking/network-topology.drawio` | 17 KB |
| `README.md` | 14 KB |
| `networking/hub-default.bicep` | 13 KB |
| `11-validation.md` | 13 KB |
| `cluster-manifests/kube-system/container-azm-ms-agentconfig.yaml` | 12 KB |
| `networking/spoke-BU0001A0008.bicep` | 12 KB |
| `03-aad.md` | 10 KB |
| `workload/traefik.yaml` | 9 KB |
| `04-networking.md` | 8 KB |
| `networking/topology.md` | 8 KB |
| `contoso-bicycle/README.md` | 8 KB |

## Core modules

- `saveenv.sh`

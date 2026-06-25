# Architecture Diagram

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

```mermaid
graph TD
    U["Consumer / User"]
    C0["cluster-manifests<br/>(9 files)"]
    U --> C0
    C1["networking<br/>(8 files)"]
    U --> C1
    C2["workload<br/>(5 files)"]
    U --> C2
    C3["contoso-bicycle<br/>(2 files)"]
    U --> C3
    RT["Runtime: Containers/Kubernetes"]
    C0 --> RT
    C1 --> RT
    C2 --> RT
    C3 --> RT
```

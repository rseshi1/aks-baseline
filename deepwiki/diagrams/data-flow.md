# Data Flow

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

```mermaid
graph LR
    In["Input / request"]
    In --> N0["cluster-manifests"]
    N0 --> N1["networking"]
    N1 --> N2["workload"]
    N2 --> N3["contoso-bicycle"]
    N3 --> Out["Output / response"]
```

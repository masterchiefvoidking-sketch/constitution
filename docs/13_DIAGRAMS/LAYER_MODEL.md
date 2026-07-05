# Layer Model

**Classification:** Fact  
**Status:** Active

## Description

Architectural layers from constitutional truth down to runtime execution.

```mermaid
graph TB
    L0["Layer 0: Constitution<br/>Truth, Laws, Taxonomy"]
    L1["Layer 1: Governance<br/>Decisions, Audits, Evolution"]
    L2["Layer 2: Infrastructure<br/>Roads, Storage, Identity"]
    L3["Layer 3: Repositories<br/>Bounded Domains"]
    L4["Layer 4: Capabilities<br/>Reusable Functions"]
    L5["Layer 5: Systems<br/>Coherent Assemblies"]
    L6["Layer 6: Services & Workbenches<br/>Runtime & Human Interface"]
    L7["Layer 7: Agents<br/>Actors & Work Execution"]

    L0 --> L1
    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
    L5 --> L6
    L6 --> L7
```

## Layer Rules

- Upper layers govern lower layers
- Lower layers must not contradict upper layers
- Changes to Layer 0–1 require ADR
- Layers may be skipped (e.g., simple repo with no separate system)

## Related Documents

- [Infrastructure](../07_INFRASTRUCTURE/README.md)
- [System Laws](../05_SYSTEM_LAWS/README.md)

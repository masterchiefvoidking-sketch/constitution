# Document Classification Reference

**Classification:** Recommendation  
**Status:** Active

## Quick Reference

| Classification | Binding | Language | Change Process |
|----------------|---------|----------|----------------|
| **Fact** | No (must be accurate) | "is", "contains", "currently" | Direct PR |
| **Law** | Yes | "must", "shall", "may not" | ADR + amendment |
| **Recommendation** | No (deviation needs rationale) | "should", "prefer" | Standard PR |
| **Proposal** | No | "proposed", "under consideration" | Future section |
| **Idea** | No | "could", "exploring", "maybe" | Future section only |

## Placement Guide

| Content Type | Section |
|--------------|---------|
| Why we exist | `00_VISION/` |
| Immutable articles | `01_CONSTITUTION/` |
| Design values | `02_PRINCIPLES/` |
| Repository rules | `03_REPOSITORY_LAWS/` |
| Capability rules | `04_CAPABILITY_LAWS/` |
| System definitions | `05_SYSTEM_LAWS/` |
| Agent rules | `06_AGENT_LAWS/` |
| Infrastructure specs | `07_INFRASTRUCTURE/` |
| Concept definitions | `08_TAXONOMY/` + `12_GLOSSARY/` |
| Process | `09_GOVERNANCE/` |
| Long-term change | `10_EVOLUTION/` |
| Decisions | `11_DECISIONS/` |
| Diagrams | `13_DIAGRAMS/` |
| Unproven ideas | `14_FUTURE/` |
| Templates | `15_APPENDIX/` |

## Related Documents

- [Style Guide](../STYLE_GUIDE.md)

# 09 — Renovation

Definition of construction renovation — modification and improvement of existing structures.

## Domain Summary

Renovation covers work that modifies, upgrades, or repurposes existing built assets. It shares lifecycle patterns with new construction but adds constraints of occupied spaces, existing conditions, and phased execution.

**Future repository:** `renovation`

## Scope

| In Scope | Out of Scope |
|---|---|
| Renovation project types | Historic preservation certification processes |
| Existing conditions assessment concepts | Structural engineering analysis (engineering) |
| Phased renovation strategies | Interior design specification (architecture) |
| Tenant improvement models | Lease administration (operations) |
| Selective demolition within renovation | Full demolition projects (covered under building) |

## Renovation vs. New Construction

| Dimension | New Construction | Renovation |
|---|---|---|
| Starting condition | Greenfield or cleared site | Existing structure |
| Unknowns | Lower | Higher (hidden conditions) |
| Occupancy | Typically vacant | Often occupied |
| Phasing | Optional | Frequently required |
| Code applicability | Current code for new work | Mix of existing and current code |

## Primary Entities

Project (type: remodeling), Asset, Phase, Scope, Inspection

## Renovation Lifecycle

```
Assess Existing Conditions → Define Scope → Plan Phasing → Execute in Phases → Inspect → Handover
```

## Principles Applied

- **Buildability** — Work must accommodate existing structure
- **Planning before execution** — Phasing critical for occupied buildings
- **Safety first** — Existing conditions may harbor hazards
- **Traceability** — Document existing conditions before modification

## Non-Goals

- No renovation project management runtime
- No existing conditions scanning technology
- No architectural design tools

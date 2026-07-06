# 04 — Planning

Definition of pre-construction planning — scheduling, phasing, permitting, and coordination before and during field execution.

## Domain Summary

Planning organizes when and how construction work proceeds. It covers master schedules, look-ahead planning, phasing strategies, permit tracking, and code compliance planning.

**Future repositories:** `construction-scheduling`, `permits`, `building-codes`, `project-management`

## Scope

| In Scope | Out of Scope |
|---|---|
| Schedule structure and milestones | Scheduling optimization algorithms |
| Phase definitions and sequencing | GIS site analysis |
| Permit types and lifecycle | Permit application automation |
| Code compliance planning concepts | Code lookup engines |
| Look-ahead planning methodology | Real-time schedule updates from field |

## Primary Entities

Schedule, Phase, Milestone, Permit (see [01_CONSTRUCTION_MODEL/ENTITIES.md](../01_CONSTRUCTION_MODEL/ENTITIES.md))

## Planning Lifecycle

```
Master Schedule → Phase Planning → Look-Ahead → Permit Acquisition → Field Coordination
```

## Principles Applied

- **Planning before execution** — Core domain principle
- **Code compliance** — Permits and code review integrated into planning
- **Buildability** — Sequences validated for constructibility

## Cross-Kingdom Interfaces

| Kingdom | Interface |
|---|---|
| engineering | Design milestones drive schedule |
| finance | Cash flow planning references schedule (finance owns cash flow) |
| governance | Permit and code changes follow governance |

## Non-Goals

- No scheduling engine
- No GIS implementation
- No automated permit submission integrations

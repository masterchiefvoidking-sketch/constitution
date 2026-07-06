# 11 — Safety

Definition of construction safety — protecting workers, occupants, and the public across all construction activity.

## Domain Summary

Safety is a cross-cutting domain that applies to every construction phase and project type. It covers hazard identification, safety planning, incident management, PPE requirements, and regulatory compliance for occupational safety.

**Future repository:** `safety-construction`

## Scope

| In Scope | Out of Scope |
|---|---|
| Hazard taxonomy | OSHA reporting automation |
| Safety plan structure | Safety training LMS platforms |
| Incident classification | Workers compensation processing (finance/operations) |
| PPE requirements by task | IoT wearable safety devices |
| Job hazard analysis methodology | Insurance risk modeling |

## Primary Entities

Hazard, Incident, SafetyPlan, PPE (see [01_CONSTRUCTION_MODEL/ENTITIES.md](../01_CONSTRUCTION_MODEL/ENTITIES.md))

## Safety Lifecycle

```
Identify Hazards → Develop Safety Plan → Brief Workers → Monitor Conditions → Report Incidents → Improve
```

## Safety Application Points

| Phase | Safety Focus |
|---|---|
| Preconstruction | Site safety assessment, plan development |
| Mobilization | Site setup, access control, utility locates |
| Construction | Daily JHAs, PPE enforcement, hazard monitoring |
| Inspection | Safety inspection before occupancy |
| Maintenance | LOTO, confined space, fall protection |
| Demolition | Structural stability, hazardous material abatement |

## Principles Applied

- **Safety first** — This is the primary principle; all others are subordinate
- **Traceability** — Incidents and near misses documented and investigated
- **Code compliance** — OSHA and local safety regulations enforced

## Cross-Kingdom Interfaces

| Kingdom | Interface |
|---|---|
| inspections | Safety inspections are a type of inspection |
| building | Field work governed by site safety plans |
| governance | Incident investigations follow governance process |

## Non-Goals

- No safety management system runtime
- No wearable device integrations
- No automated regulatory reporting

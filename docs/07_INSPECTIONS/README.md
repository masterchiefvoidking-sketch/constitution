# 07 — Inspections

Definition of construction inspections — quality verification, code compliance, and deficiency management.

## Domain Summary

Inspections verify that work meets specifications, codes, and quality standards. The domain covers inspection types, scheduling, deficiency tracking, punch lists, and certificates of compliance.

**Future repositories:** `inspections`, `quality-control`

## Scope

| In Scope | Out of Scope |
|---|---|
| Inspection types and triggers | Inspection scheduling engines |
| Deficiency classification | Photo/video capture platforms |
| Punch list structure | Third-party inspection app integrations |
| Certificate types | Automated code checking |
| Quality hold points | Non-conformance financial impact (finance) |

## Primary Entities

Inspection, Deficiency, PunchList, Certificate (see [01_CONSTRUCTION_MODEL/ENTITIES.md](../01_CONSTRUCTION_MODEL/ENTITIES.md))

## Inspection Lifecycle

```
Schedule Inspection → Perform Review → Record Findings → Issue Deficiencies → Re-inspect → Issue Certificate
```

## Inspection Types

| Type | Trigger | Purpose |
|---|---|---|
| Rough-in | Before concealment | Verify systems before covering |
| Final | At completion | Verify finished work |
| Code | Regulatory requirement | Demonstrate code compliance |
| Quality | Quality plan milestone | Verify specification conformance |
| Safety | Safety plan requirement | Verify safe conditions |
| Pre-purchase | Property transaction | Assess condition before acquisition |

## Principles Applied

- **Quality** — Inspections are the primary quality verification mechanism
- **Code compliance** — Regulatory inspections enforce code adherence
- **Traceability** — Inspection records are permanent project documentation

## Non-Goals

- No inspection scheduling engine
- No provider integrations for third-party inspectors
- No automated plan review

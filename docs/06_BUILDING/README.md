# 06 — Building

Definition of field execution and construction delivery — the physical act of building.

## Domain Summary

Building is where plans become physical reality. It covers job site operations, crew management, equipment utilization, daily logging, and field coordination. Execution runtimes belong in future repositories.

**Future repositories:** `field-management`, `job-sites`, `crews`, `equipment`

## Scope

| In Scope | Out of Scope |
|---|---|
| Job site structure and lifecycle | Real-time GPS tracking |
| Crew composition and assignment | Payroll and HR systems |
| Equipment types and allocation | Equipment telematics integrations |
| Daily log structure | IoT sensor platforms |
| Field coordination concepts | BIM field apps |
| Substantial completion criteria | Progress billing (finance) |

## Primary Entities

JobSite, Crew, Equipment, DailyLog, WorkPackage (see [01_CONSTRUCTION_MODEL/ENTITIES.md](../01_CONSTRUCTION_MODEL/ENTITIES.md))

## Building Lifecycle

```
Mobilize Site → Execute Work Packages → Log Daily Activity → Coordinate Trades → Achieve Substantial Completion
```

## Project Types

Building execution applies across residential, commercial, industrial, infrastructure, and remodeling project types.

## Principles Applied

- **Safety first** — Site safety plans required before work
- **Buildability** — Field methods match planned sequences
- **Quality** — Work performed to specification
- **Traceability** — Daily logs and submittals create audit trail

## Cross-Kingdom Interfaces

| Kingdom | Interface |
|---|---|
| engineering | RFIs and design clarifications |
| inspections | Work inspected before concealment |
| safety | Safety plans govern all field activity |

## Non-Goals

- No field management runtime
- No CAD or BIM field integration
- No equipment telematics

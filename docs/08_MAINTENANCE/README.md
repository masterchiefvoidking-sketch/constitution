# 08 — Maintenance

Definition of construction maintenance — ongoing upkeep of built assets after handover.

## Domain Summary

Maintenance keeps built environments functional, safe, and efficient over their service life. It covers work orders, service records, preventive maintenance, warranties, and asset registers.

**Future repositories:** `maintenance`, `facilities`, `asset-lifecycle`

## Scope

| In Scope | Out of Scope |
|---|---|
| Work order structure and lifecycle | CMMS implementations |
| Service record documentation | IoT predictive maintenance platforms |
| Preventive maintenance concepts | Energy management systems |
| Warranty tracking structure | Insurance claims processing |
| Asset register model | Financial depreciation (finance) |

## Primary Entities

WorkOrder, ServiceRecord, Warranty, AssetRegister, Asset (see [01_CONSTRUCTION_MODEL/ENTITIES.md](../01_CONSTRUCTION_MODEL/ENTITIES.md))

## Maintenance Lifecycle

```
Identify Need → Create Work Order → Schedule Service → Perform Work → Record Service → Close
```

## Maintenance Types

| Type | Description |
|---|---|
| Preventive | Scheduled upkeep to prevent failure |
| Corrective | Repair after failure or deficiency |
| Predictive | Maintenance based on condition monitoring |
| Emergency | Urgent response to safety or operational failure |

## Principles Applied

- **Maintainability** — Assets designed for serviceability
- **Durability** — Maintenance extends asset service life
- **Lifecycle thinking** — Maintenance is a permanent phase after construction
- **Safety first** — Maintenance work follows safety protocols

## Cross-Kingdom Interfaces

| Kingdom | Interface |
|---|---|
| property-management | Maintenance requests originate from property operations |
| finance | Maintenance costs tracked in operating budgets |
| inspections | Inspection findings may generate maintenance work orders |

## Non-Goals

- No CMMS runtime
- No IoT sensor integrations
- No provider integrations

# 10 — Property Management

Definition of property and facilities management — operating built environments after construction handover.

## Domain Summary

Property management covers the ongoing operation of buildings and grounds: tenant relations, lease administration support, facilities operations, and capital planning for property improvements. Financial lease terms belong to finance; construction defines the physical operations domain.

**Future repositories:** `property-management`, `facilities`

## Scope

| In Scope | Out of Scope |
|---|---|
| Property operations structure | Lease legal documents (operations/finance) |
| Facilities management concepts | Tenant billing (finance) |
| Space management models | Real estate investment analysis (finance) |
| Capital improvement planning links | Property marketing (commerce) |
| Occupant request workflows | Access control systems |

## Primary Entities

Asset, Location, WorkOrder, Project (for capital improvements)

## Property Management Lifecycle

```
Acquire Property → Operate → Maintain → Plan Improvements → Execute Renovation → Continue Operations
```

## Facilities Functions

| Function | Description |
|---|---|
| Space management | Tracking and allocating physical space |
| Utilities management | Monitoring and maintaining building systems |
| Grounds maintenance | Exterior and landscape upkeep |
| Vendor coordination | Managing service providers for property needs |
| Capital planning | Identifying and prioritizing improvement projects |

## Principles Applied

- **Lifecycle thinking** — Property management is the long-term operational phase
- **Maintainability** — Operations depend on maintainable construction
- **Cost awareness** — CAPEX vs. OPEX distinction informs improvement decisions

## Cross-Kingdom Interfaces

| Kingdom | Interface |
|---|---|
| maintenance | Work orders fulfill property maintenance needs |
| renovation | Capital improvements executed as renovation projects |
| finance | Operating and capital budgets |
| operations | Business operations using the property |

## Non-Goals

- No property management software runtime
- No lease management system
- No tenant portal integrations

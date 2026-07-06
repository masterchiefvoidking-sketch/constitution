# Construction Domains

Eleven domains define the scope of physical construction within the ecosystem. Each domain maps to one or more future specialized repositories.

## Domain Catalog

| # | Domain | Purpose | Future Repositories |
|---|---|---|---|
| 1 | Projects | Physical work organized as deliverable efforts | `project-management`, `job-sites` |
| 2 | Estimating | Cost and quantity forecasting for construction work | `estimating`, `scopes`, `takeoffs`, `cost-estimation` |
| 3 | Planning | Pre-construction scheduling, phasing, and coordination | `construction-scheduling`, `permits`, `building-codes` |
| 4 | Procurement | Sourcing materials, suppliers, and construction contracts | `materials`, `suppliers`, `contracts-construction` |
| 5 | Building | Field execution and construction delivery | `field-management`, `crews`, `equipment`, `job-sites` |
| 6 | Inspections | Verification of work quality and code compliance | `inspections`, `quality-control` |
| 7 | Maintenance | Ongoing upkeep of built assets | `maintenance`, `facilities`, `asset-lifecycle` |
| 8 | Renovation | Modification and improvement of existing structures | `renovation` |
| 9 | Property Management | Operations of properties and facilities | `property-management`, `facilities` |
| 10 | Safety | Worker and site safety across all construction activity | `safety-construction` |
| 11 | Analytics | Construction performance measurement and insight | `construction-analytics` |

## Project Types Supported

| Type | Description |
|---|---|
| Residential | Single-family, multi-family, and housing construction |
| Commercial | Offices, retail, hospitality, and commercial buildings |
| Industrial | Plants, warehouses, and industrial facilities |
| Infrastructure | Roads, bridges, utilities, and public works |
| Remodeling | Interior and exterior modifications to existing structures |
| Maintenance | Recurring upkeep and service work |
| Inspections | Assessment and compliance verification |

## Cross-Domain Flow

```
Concept → Estimating → Planning → Procurement → Building → Inspections
                                                              ↓
                                    Maintenance ← Renovation ← Property Management
                                           ↑
                                        Safety (cross-cutting)
                                           ↑
                                    Analytics (cross-cutting)
```

Safety and analytics apply across all domains. Finance consumes cost data from estimating; commerce handles transactions for procurement; engineering provides design artifacts consumed by planning and building.

## Domain Maturity

All domains are at **Defined** maturity in this foundation. Implementation maturity advances through future specialized repositories per [13_ROADMAP/SEQUENCE.md](../13_ROADMAP/SEQUENCE.md).

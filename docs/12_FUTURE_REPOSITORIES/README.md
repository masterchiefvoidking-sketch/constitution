# 12 — Future Repositories

Plans for specialized repositories that will implement construction domains. These are **plans only** — no implementations exist.

## Repository Index

| Repository | Domain | Plan |
|---|---|---|
| [estimating](estimating.md) | Estimating | Cost and bid assembly |
| [scopes](scopes.md) | Estimating | Scope definition and boundaries |
| [takeoffs](takeoffs.md) | Estimating | Quantity measurement |
| [cost-estimation](cost-estimation.md) | Estimating | Unit cost modeling |
| [materials](materials.md) | Procurement | Material catalog and specifications |
| [suppliers](suppliers.md) | Procurement | Supplier qualification and management |
| [contracts-construction](contracts-construction.md) | Procurement | Construction contract models |
| [permits](permits.md) | Planning | Permit tracking and lifecycle |
| [building-codes](building-codes.md) | Planning | Code reference and compliance |
| [project-management](project-management.md) | Projects | Project delivery management |
| [construction-scheduling](construction-scheduling.md) | Planning | Schedule creation and management |
| [field-management](field-management.md) | Building | Field operations coordination |
| [job-sites](job-sites.md) | Building | Job site management |
| [crews](crews.md) | Building | Crew assignment and tracking |
| [equipment](equipment.md) | Building | Equipment allocation and tracking |
| [inspections](inspections.md) | Inspections | Inspection workflow management |
| [quality-control](quality-control.md) | Inspections | Quality assurance processes |
| [maintenance](maintenance.md) | Maintenance | Maintenance work order management |
| [renovation](renovation.md) | Renovation | Renovation project management |
| [property-management](property-management.md) | Property Management | Property operations |
| [facilities](facilities.md) | Property Management | Facilities operations |
| [asset-lifecycle](asset-lifecycle.md) | Maintenance | Asset lifecycle tracking |
| [safety-construction](safety-construction.md) | Safety | Construction safety management |
| [construction-analytics](construction-analytics.md) | Analytics | Construction performance analytics |

## Common Repository Structure

Each future repository will follow this documentation-first pattern:

```
<repository>/
├── README.md           # Domain scope and mission
├── docs/
│   ├── MODEL.md        # Domain-specific entity schemas
│   ├── LIFECYCLE.md    # Domain-specific lifecycle rules
│   ├── CONTRACTS.md    # Inter-repository interfaces
│   └── ARCHITECTURE.md # Implementation architecture
└── repair/
    └── BASELINE_RESULT.md
```

Runtime code, when added, lives outside `docs/` and follows the repository's own conventions.

## Creation Process

1. Domain definition exists in Construction (done for all 11 domains)
2. Repository plan reviewed (this section)
3. Governance approves creation
4. Repository scaffolded with documentation
5. Foundation adapters implemented
6. Domain logic implemented
7. Contracts published to registry

See [13_ROADMAP/SEQUENCE.md](../13_ROADMAP/SEQUENCE.md) for recommended creation order.

# Project Lifecycle

Stages a construction project passes through from inception to completion.

## Lifecycle Stages

| Stage | Description | Primary Domains |
|---|---|---|
| 1. Concept | Initial idea, feasibility, and site selection | Projects, Planning |
| 2. Preconstruction | Estimating, permitting, design coordination | Estimating, Planning, Procurement |
| 3. Mobilization | Site setup, contracts, resource allocation | Building, Procurement, Safety |
| 4. Construction | Field execution of defined scope | Building, Inspections, Safety |
| 5. Closeout | Punch lists, commissioning, documentation | Inspections, Projects |
| 6. Handover | Transfer to owner or operator | Property Management, Maintenance |
| 7. Warranty | Defect liability period | Maintenance, Inspections |
| 8. Demolition | End-of-life removal (when applicable) | Building, Safety |

## State Transitions

```
Concept → Preconstruction → Mobilization → Construction → Closeout → Handover
                                                                        ↓
                                                              Maintenance / Operations
                                                                        ↓
                                                                   Demolition (optional)
```

## Governance

- Stage transitions require qualification gates (qualification foundation)
- Scope changes during construction follow change order process
- Events emitted at each transition (events foundation)
- Financial milestones reference finance kingdom; construction owns the physical milestone definitions

## Non-Goals

- Automated scheduling optimization (future `construction-scheduling`)
- Real-time field tracking (future `field-management`)
- Financial closeout accounting (finance kingdom)

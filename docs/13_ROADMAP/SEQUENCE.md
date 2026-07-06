# Repository Creation Sequence

Recommended order for creating future construction repositories, respecting dependencies.

## Sequence

| Order | Repository | Phase | Depends On | Rationale |
|---|---|---|---|---|
| 1 | `scopes` | 1 | Kingdom foundation | Scope must be defined before estimating |
| 2 | `takeoffs` | 1 | scopes | Quantities require defined scope |
| 3 | `cost-estimation` | 1 | takeoffs | Unit costs apply to measured quantities |
| 4 | `estimating` | 1 | scopes, takeoffs, cost-estimation | Estimates assemble scope, quantities, and costs |
| 5 | `building-codes` | 2 | Kingdom foundation | Code reference needed for planning |
| 6 | `permits` | 2 | building-codes | Permits reference code requirements |
| 7 | `project-management` | 2 | estimating | Projects organize estimates into deliverables |
| 8 | `construction-scheduling` | 2 | project-management | Schedules organize project work |
| 9 | `safety-construction` | 3 | project-management | Safety plans required before field work |
| 10 | `materials` | 3 | scopes | Materials fulfill scope requirements |
| 11 | `suppliers` | 3 | materials | Suppliers provide materials |
| 12 | `contracts-construction` | 3 | scopes, suppliers | Contracts govern scope and supply |
| 13 | `job-sites` | 4 | project-management | Sites host field work |
| 14 | `crews` | 4 | job-sites | Crews work at sites |
| 15 | `equipment` | 4 | job-sites | Equipment deployed to sites |
| 16 | `field-management` | 4 | job-sites, crews, equipment | Field ops coordinate sites, crews, and equipment |
| 17 | `inspections` | 5 | field-management | Inspections verify field work |
| 18 | `quality-control` | 5 | inspections | QA processes build on inspections |
| 19 | `maintenance` | 6 | project-management | Maintenance follows project handover |
| 20 | `asset-lifecycle` | 6 | maintenance | Asset tracking spans maintenance history |
| 21 | `renovation` | 6 | project-management, asset-lifecycle | Renovation modifies existing assets |
| 22 | `facilities` | 6 | maintenance, asset-lifecycle | Facilities ops manage maintained assets |
| 23 | `property-management` | 6 | facilities, maintenance | Property ops encompass facilities |
| 24 | `construction-analytics` | 7 | All operational repos | Analytics consumes cross-domain data |

## Next Recommended Repository

**`scopes`** (Phase 1, Order 1)

Scopes is the recommended first implementation repository because every other construction domain depends on defined work boundaries. Without scope definition, estimating, procurement, building, and inspections lack a common work reference.

## Dependency Graph

```
scopes → takeoffs → cost-estimation → estimating
                                          ↓
building-codes → permits          project-management
                      ↓                    ↓
                 (planning)     construction-scheduling
                                          ↓
              materials → suppliers → contracts-construction
                                          ↓
              job-sites → crews → equipment → field-management
                                          ↓
                              inspections → quality-control
                                          ↓
              maintenance → asset-lifecycle → renovation
                              ↓                    ↓
                          facilities → property-management
                                          ↓
                              construction-analytics
```

Safety (`safety-construction`) is cross-cutting and should be created before field execution (order 9).

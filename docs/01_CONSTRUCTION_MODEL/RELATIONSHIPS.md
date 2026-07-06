# Construction Relationships

Universal relationship types connecting construction entities across the lifecycle.

## Universal Relation Types

| Relation | From → To | Description |
|---|---|---|
| contains | Project → Scope | A project includes defined scope |
| comprises | Scope → WorkPackage | Scope breaks down into work packages |
| located_at | Project, Asset → Location | Physical placement |
| estimates | Estimate → Scope | An estimate covers a scope |
| derives_from | Takeoff → Plan | Quantities derived from design documents |
| schedules | Schedule → WorkPackage | Activities assigned to work |
| precedes | Phase → Phase | Sequential project phases |
| requires | WorkPackage → Permit | Work gated by regulatory approval |
| sources | Material → Supplier | Material origin |
| governs | Contract → Scope | Contractual scope definition |
| performs | Crew → WorkPackage | Labor assignment |
| uses | WorkPackage → Equipment | Equipment allocation |
| inspects | Inspection → WorkPackage | Quality verification target |
| identifies | Inspection → Deficiency | Non-conformance discovery |
| maintains | WorkOrder → Asset | Upkeep relationship |
| renovates | Project → Asset | Modification of existing asset |
| mitigates | SafetyPlan → Hazard | Risk reduction |
| reports | DailyLog → JobSite | Field activity record |

## Lifecycle Relationships

```
Project ──contains──▶ Scope ──comprises──▶ WorkPackage
   │                      │
   │                      ├──estimates──▶ Estimate ──derives_from──▶ Takeoff
   │                      │
   │                      ├──schedules──▶ Schedule
   │                      │
   │                      ├──governs──▶ Contract
   │                      │
   │                      ├──performs──▶ Crew
   │                      │
   │                      └──inspects──▶ Inspection ──identifies──▶ Deficiency
   │
   └──located_at──▶ Location (JobSite)
```

## Cross-Kingdom Relationships

| Relation | External Kingdom | Description |
|---|---|---|
| designed_by | engineering | Engineering artifacts inform scope |
| budgeted_by | finance | Financial budgets reference estimates |
| purchased_via | commerce | Commercial transactions fulfill procurement |
| specified_by | architecture | Architectural intent defines requirements |

Construction defines these relationships conceptually. Contract specifications belong in the contracts foundation.

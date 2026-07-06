# Construction Entities

Primary entities that form the construction domain model. Attributes are defined at the conceptual level; schemas belong in future repositories.

## Primitives

| Entity | Description |
|---|---|
| Project | A bounded effort to create, modify, maintain, or demolish a physical asset |
| Asset | A built structure, system, or environment with a physical presence |
| Scope | The defined work boundary for a project or phase |
| WorkPackage | A discrete unit of construction work within a scope |
| Location | A physical place where work occurs (site, building, floor, room) |

## Estimating Entities

| Entity | Description |
|---|---|
| Estimate | A forecast of cost, quantity, or duration for defined scope |
| Takeoff | Measured quantities derived from plans or field conditions |
| CostItem | A line item representing labor, material, equipment, or subcontract cost |
| Allowance | A provisional cost allocation for undefined scope |

## Planning Entities

| Entity | Description |
|---|---|
| Schedule | A time-ordered plan of construction activities |
| Phase | A major segment of project delivery |
| Milestone | A significant project checkpoint |
| Permit | Regulatory authorization required before work proceeds |

## Procurement Entities

| Entity | Description |
|---|---|
| Material | A physical good consumed in construction |
| Supplier | An entity that provides materials or services |
| PurchaseOrder | A formal request to acquire materials or services |
| Contract | A binding agreement for construction work or supply |

## Building Entities

| Entity | Description |
|---|---|
| JobSite | The physical location where construction work is performed |
| Crew | A group of workers assigned to perform construction tasks |
| Equipment | Tools and machinery used in construction |
| DailyLog | A record of field activity for a given day |
| Submittal | Documentation submitted for review before installation |

## Inspection Entities

| Entity | Description |
|---|---|
| Inspection | A formal review of work for quality or compliance |
| Deficiency | A condition that fails to meet specification or code |
| PunchList | A collection of items requiring correction before closeout |
| Certificate | Documentation of passed inspection or compliance |

## Maintenance Entities

| Entity | Description |
|---|---|
| WorkOrder | A request to perform maintenance on an asset |
| ServiceRecord | Documentation of maintenance performed |
| Warranty | A guarantee of workmanship or material performance |
| AssetRegister | An inventory of maintainable assets within a property |

## Safety Entities

| Entity | Description |
|---|---|
| Hazard | A condition with potential to cause harm |
| Incident | An unplanned event resulting in or risking injury or damage |
| SafetyPlan | Documented procedures for safe work execution |
| PPE | Personal protective equipment required for tasks |

## Entity Ownership

| Entity Group | Future Repository |
|---|---|
| Estimate, Takeoff, CostItem | `estimating`, `takeoffs`, `cost-estimation` |
| Schedule, Phase, Milestone | `construction-scheduling`, `project-management` |
| Material, Supplier | `materials`, `suppliers` |
| JobSite, Crew, Equipment | `job-sites`, `crews`, `equipment`, `field-management` |
| Inspection, Deficiency | `inspections`, `quality-control` |
| WorkOrder, ServiceRecord | `maintenance`, `facilities`, `asset-lifecycle` |

# Kingdom Boundaries

Clear boundaries prevent Construction from absorbing concerns that belong elsewhere.

## Construction Owns

| Area | Scope |
|---|---|
| Architecture | How construction domains relate to each other and to foundations |
| Vocabulary | Terms, entities, relationships, and lifecycle states for physical projects |
| Project lifecycle | Stages from concept through closeout and demolition |
| Asset lifecycle | Creation, operation, maintenance, renovation, and retirement of built assets |
| Roadmap | When and how domains become repositories |
| Domains | Definitions of the eleven construction domains |
| Future ecosystem | Plans for specialized repositories |

## Construction Does Not Own

| Area | Owner | Reason |
|---|---|---|
| Engineering design | `engineering` kingdom | Structural, MEP, civil, and technical engineering |
| Financial systems | `finance` kingdom | Budgets, invoices, payments, and cost accounting |
| Commercial transactions | `commerce` kingdom | Purchasing commerce and vendor marketplaces |
| Business operations | `operations` kingdom | Non-construction operational workflows |
| Manufacturing | `manufacturing` kingdom | Factory production and fabrication systems |
| Architectural design | `architecture` kingdom | Architectural intent and aesthetic specification |
| Estimating engines | `estimating`, `cost-estimation` (future) | Quantity takeoff calculations and cost models |
| CAD/BIM tools | Engineering and future repos | Drawing production and model authoring |
| GIS systems | Future specialized repos | Geospatial mapping and site analysis |
| Provider integrations | Future specialized repos | Third-party SaaS and vendor API connections |

## Foundation Consumption

Construction **consumes** these foundations without redefining them:

- **constitution** — Kingdom is chartered under ecosystem law
- **governance** — Changes follow governance processes
- **standards** — Formats and conventions align with ecosystem standards
- **contracts** — Inter-kingdom interfaces use defined contracts
- **identity** — Authorship and provenance use identity primitives
- **storage** — Artifacts persist through storage foundation
- **events** — Lifecycle transitions emit events
- **orchestrator** — Cross-kingdom workflows coordinate through orchestrator
- **resources** — Access and allocation use resource primitives
- **registry** — Kingdom and repositories register centrally
- **qualification** — Quality gates validate construction artifacts

## Boundary Test

Before adding content to Construction, ask:

1. Is this a **definition** or an **implementation**? → Only definitions belong here.
2. Does another kingdom or foundation already own this? → Reference it, don't duplicate.
3. Will this become a specialized repository? → Plan it in 12_FUTURE_REPOSITORIES, don't build it here.
4. Does this involve money, engineering calculations, or manufacturing? → It belongs elsewhere.

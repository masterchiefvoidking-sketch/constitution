# 03 — Estimating

Definition of the construction estimating domain — forecasting cost, quantity, and duration for defined scope.

## Domain Summary

Estimating translates scope into quantified forecasts. It includes scope definition, quantity takeoffs, unit costing, and bid assembly. Construction defines the domain; calculation engines belong in future repositories.

**Future repositories:** `estimating`, `scopes`, `takeoffs`, `cost-estimation`

## Scope

| In Scope | Out of Scope |
|---|---|
| Estimate structure and lifecycle | Estimating calculation engines |
| Takeoff methodology concepts | CAD-based automated takeoff |
| Cost item taxonomy | Financial accounting and invoicing |
| Scope boundary definition | Vendor pricing negotiations (commerce) |
| Bid assembly process | Payment processing (finance) |

## Primary Entities

Estimate, Takeoff, CostItem, Allowance, Scope (see [01_CONSTRUCTION_MODEL/ENTITIES.md](../01_CONSTRUCTION_MODEL/ENTITIES.md))

## Estimating Lifecycle

```
Define Scope → Measure Quantities → Apply Unit Costs → Add Markups → Review → Submit Bid
```

## Cross-Kingdom Interfaces

| Kingdom | Interface |
|---|---|
| finance | Estimates feed budgets and cost tracking |
| engineering | Plans and specifications inform takeoffs |
| commerce | Supplier pricing informs unit costs |

## Non-Goals

- No estimating engine in this repository
- No CAD integration for automated measurement
- No real-time pricing feeds from vendors

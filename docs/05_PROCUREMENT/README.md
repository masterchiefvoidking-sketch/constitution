# 05 — Procurement

Definition of construction procurement — sourcing materials, suppliers, and construction contracts.

## Domain Summary

Procurement covers the acquisition intent for construction: what materials are needed, which suppliers provide them, and how contracts govern supply and installation. Transactional purchasing belongs to commerce; construction defines the domain model.

**Future repositories:** `materials`, `suppliers`, `contracts-construction`

## Scope

| In Scope | Out of Scope |
|---|---|
| Material taxonomy and attributes | Inventory management systems |
| Supplier qualification criteria | Vendor marketplace (commerce) |
| Purchase order structure | Payment processing (finance) |
| Construction contract types | Legal contract execution engines |
| Submittal and approval workflow | E-procurement platform integrations |

## Primary Entities

Material, Supplier, PurchaseOrder, Contract, Submittal (see [01_CONSTRUCTION_MODEL/ENTITIES.md](../01_CONSTRUCTION_MODEL/ENTITIES.md))

## Procurement Lifecycle

```
Identify Need → Source Supplier → Issue PO/Contract → Receive/Deliver → Verify → Close
```

## Cross-Kingdom Interfaces

| Kingdom | Interface |
|---|---|
| commerce | Transactions fulfill purchase orders |
| finance | Invoices and payments reference POs |
| engineering | Specifications define material requirements |

## Principles Applied

- **Traceability** — Material origin and submittal approval documented
- **Quality** — Submittals verified before installation
- **Cost awareness** — Procurement costs feed estimates

## Non-Goals

- No provider integrations
- No vendor marketplace
- No payment processing

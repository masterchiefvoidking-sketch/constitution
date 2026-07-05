# LAW-002 — Infrastructure Classification

**Classification:** Law  
**Status:** Active

## Text

**Infrastructure** is shared foundation that multiple systems depend on. Infrastructure is not owned by a single system; it is governed as common roads, rivers, bridges, and ports.

## Infrastructure Categories

See [Infrastructure](../07_INFRASTRUCTURE/README.md) for full taxonomy:

- Roads (transport, routing)
- Rivers (data flow)
- Bridges (integration between domains)
- Ports (entry points, APIs)
- Identity, Storage, Scheduling, Events, Search, Networking

## Rules

1. Infrastructure must be replaceable in principle
2. Infrastructure interfaces are documented in constitution or dedicated infrastructure repositories
3. Systems may not embed infrastructure concerns without abstraction
4. New infrastructure requires ADR

## Related Documents

- [Infrastructure](../07_INFRASTRUCTURE/README.md)
- [Taxonomy — Infrastructure concepts](../08_TAXONOMY/README.md)

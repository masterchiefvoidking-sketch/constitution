# Infrastructure

**Classification:** Recommendation  
**Status:** Active  
**Scope:** Shared foundation — roads, rivers, bridges, ports, and cross-cutting concerns

## Purpose

Infrastructure is the common foundation that connects systems, repositories, and agents. It is governed as shared civilization resources, not as features of individual systems.

## Domains

| Domain | Document | Description |
|--------|----------|-------------|
| Roads | [ROADS.md](ROADS.md) | Transport, routing, message paths |
| Rivers | [RIVERS.md](RIVERS.md) | Data flow, streams, pipelines |
| Bridges | [BRIDGES.md](BRIDGES.md) | Integration between domains |
| Ports | [PORTS.md](PORTS.md) | Entry points, APIs, gateways |
| Communication | [COMMUNICATION.md](COMMUNICATION.md) | Channels, protocols, messaging |
| Identity | [IDENTITY.md](IDENTITY.md) | Authentication, authorization, agents |
| Storage | [STORAGE.md](STORAGE.md) | Persistent data, files, archives |
| Scheduling | [SCHEDULING.md](SCHEDULING.md) | Jobs, cron, workflows, timing |
| Events | [EVENTS.md](EVENTS.md) | Event bus, pub/sub, notifications |
| Search | [SEARCH.md](SEARCH.md) | Indexing, discovery, query |
| Networking | [NETWORKING.md](NETWORKING.md) | Network topology, DNS, connectivity |

## Principles

1. Infrastructure is **shared** — not owned by a single system
2. Infrastructure is **replaceable** — interfaces documented
3. Infrastructure is **invisible** — when working, it requires no attention
4. New infrastructure requires **ADR**

## Related Documents

- [System Laws — Infrastructure](../05_SYSTEM_LAWS/LAW-002-INFRASTRUCTURE.md)
- [Diagrams — Layer Model](../13_DIAGRAMS/LAYER_MODEL.md)

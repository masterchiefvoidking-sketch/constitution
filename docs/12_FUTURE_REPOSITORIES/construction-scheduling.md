# Future Repository: construction-scheduling

**Domain:** Planning  
**Phase:** 3  
**Status:** Planned

## Mission

Create and manage construction schedules.

## Scope

| In Scope | Out of Scope |
|---|---|
| Domain-specific entity management | Cross-kingdom financial systems |
| Lifecycle workflows for this domain | Provider SaaS integrations |
| Foundation adapter consumption | CAD, BIM, or GIS engines |
| Contract interface definitions | Runtime unrelated to this domain |

## Primary Entities

See [01_CONSTRUCTION_MODEL/ENTITIES.md](../01_CONSTRUCTION_MODEL/ENTITIES.md) for entity definitions in the Planning domain.

## Foundation Dependencies

identity, storage, events, standards, contracts, qualification

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `construction-scheduling.create` | inbound | Create domain entity |
| `construction-scheduling.read` | inbound | Retrieve domain entity |
| `construction-scheduling.update` | inbound | Update domain entity |
| `construction-scheduling.list` | inbound | Query domain entities |

Contract payloads will be defined when this repository is created.

## Lifecycle

Create → Configure → Operate → Maintain → Retire

## Kingdom Reference

This repository implements a portion of the Construction kingdom defined in [00_OVERVIEW/DOMAINS.md](../00_OVERVIEW/DOMAINS.md). It does not own engineering, finance, commerce, or manufacturing concerns.

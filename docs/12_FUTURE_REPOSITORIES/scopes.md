# Future Repository: scopes

**Domain:** Estimating  
**Phase:** 1  
**Status:** Planned

## Mission

Define and manage construction scope boundaries and work packages.

## Scope

| In Scope | Out of Scope |
|---|---|
| Domain-specific entity management | Cross-kingdom financial systems |
| Lifecycle workflows for this domain | Provider SaaS integrations |
| Foundation adapter consumption | CAD, BIM, or GIS engines |
| Contract interface definitions | Runtime unrelated to this domain |

## Primary Entities

See [01_CONSTRUCTION_MODEL/ENTITIES.md](../01_CONSTRUCTION_MODEL/ENTITIES.md) for entity definitions in the Estimating domain.

## Foundation Dependencies

identity, storage, events, standards, contracts, qualification

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `scopes.create` | inbound | Create domain entity |
| `scopes.read` | inbound | Retrieve domain entity |
| `scopes.update` | inbound | Update domain entity |
| `scopes.list` | inbound | Query domain entities |

Contract payloads will be defined when this repository is created.

## Lifecycle

Create → Configure → Operate → Maintain → Retire

## Kingdom Reference

This repository implements a portion of the Construction kingdom defined in [00_OVERVIEW/DOMAINS.md](../00_OVERVIEW/DOMAINS.md). It does not own engineering, finance, commerce, or manufacturing concerns.

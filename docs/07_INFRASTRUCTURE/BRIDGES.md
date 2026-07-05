# Infrastructure — Bridges

**Classification:** Recommendation  
**Status:** Active  
**Scope:** Integration between domains

## Definition

**Bridges** connect disparate domains — translating protocols, formats, or trust boundaries so systems can interoperate without merging.

## Examples

- API adapters between external services and internal capabilities
- Format converters (JSON ↔ protobuf)
- Webhook receivers
- Federation gateways

## Requirements

- Bridge purpose and translation rules are documented
- Bridges are thin — business logic belongs in capabilities
- Bridge failure must not corrupt either domain

## Related Documents

- [Ports](PORTS.md)
- [Capability Laws](../04_CAPABILITY_LAWS/README.md)

# Infrastructure — Ports

**Classification:** Recommendation  
**Status:** Active  
**Scope:** Entry points, APIs, and gateways

## Definition

**Ports** are the documented entry points where external or cross-system access enters the ecosystem.

## Examples

- REST API gateways
- GraphQL endpoints
- gRPC services
- Webhook endpoints
- CLI entry points

## Requirements

- Every port has documented interface contract
- Authentication and authorization per Identity infrastructure
- Versioning strategy for breaking changes
- Rate limiting and abuse protection where exposed

## Related Documents

- [System Laws — Service](../05_SYSTEM_LAWS/LAW-004-SERVICE.md)
- [Identity](IDENTITY.md)

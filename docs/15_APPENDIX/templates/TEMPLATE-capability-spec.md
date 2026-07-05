# Capability: capability-name

**Classification:** Fact  
**Status:** Active  
**Owner Repository:** repository-name  
**Lifecycle:** active | deprecated | retired

## Purpose

What this capability does in one paragraph.

## Interface

### Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| param | string | yes | Description |

### Outputs

| Field | Type | Description |
|-------|------|-------------|
| result | object | Description |

### Errors

| Code | Condition | Recovery |
|------|-----------|----------|
| ERR_001 | When X happens | Do Y |

## Scope

### Does

- Responsibility 1
- Responsibility 2

### Does Not

- Excluded responsibility 1
- Excluded responsibility 2

## Dependencies

- Infrastructure: storage, identity, etc.
- Capabilities: other-capability-name

## Consumers

| Consumer | Usage |
|----------|-------|
| system-name | How it uses this capability |

## Deployment

How this capability is deployed (service name, port, etc.) if applicable.

## Related Documents

- [Capability Laws](../../04_CAPABILITY_LAWS/README.md)
- [Taxonomy — Capability](../../08_TAXONOMY/CAPABILITY.md)
- ADR-NNNN: Capability creation decision

# Agent Authority Grant: agent-name

**Classification:** Fact  
**Status:** Active  
**Agent Type:** human | software | hybrid  
**Lifecycle:** defined | active | suspended | retired

## Identity

| Field | Value |
|-------|-------|
| Agent ID | unique-identifier |
| Display Name | Human-readable name |
| Owner | Accountable person or role |

## Purpose

What this agent is designed to do. One primary specialization.

## Authority Level

| Level | Granted |
|-------|---------|
| Read | yes / no |
| Write | yes / no |
| Execute | yes / no |
| Admin | yes / no |

## Permissions

### Repositories

| Repository | Operations |
|------------|------------|
| repo-name | read, write, deploy |

### Capabilities

| Capability | Operations |
|------------|------------|
| capability-name | invoke |

### Infrastructure

| Resource | Operations |
|----------|------------|
| storage-bucket | read, write |
| event-bus | publish, subscribe |

## Boundaries

### May

- Permitted action 1
- Permitted action 2

### May Not

- Prohibited action 1
- Prohibited action 2

## Communication

| Channel | Direction | Purpose |
|---------|-----------|---------|
| channel-name | inbound / outbound | Description |

## Lifecycle

| Event | Date | Notes |
|-------|------|-------|
| Defined | YYYY-MM-DD | |
| Activated | YYYY-MM-DD | |
| Suspended | | |
| Retired | | |

## Replacement

Successor agent and handoff plan (if applicable).

## Related Documents

- [Agent Laws](../../06_AGENT_LAWS/README.md)
- [Infrastructure — Identity](../../07_INFRASTRUCTURE/IDENTITY.md)
- ADR-NNNN: Agent authority grant (if required)

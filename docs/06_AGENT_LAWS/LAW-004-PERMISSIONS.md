# LAW-004 — Permissions

**Classification:** Law  
**Status:** Active

## Text

Permissions are the concrete manifestation of authority — specific actions an agent may or may not perform.

## Permission Model

Permissions are granted per:

- **Repository** — Which repos the agent may access
- **Capability** — Which capabilities the agent may invoke
- **Infrastructure** — Which infrastructure the agent may use
- **Operation** — Create, read, update, delete, deploy, etc.

## Rules

1. Default deny — no permission without explicit grant
2. Least privilege — minimum permissions for the task
3. Permissions are auditable
4. Permission changes require documentation

## Related Documents

- [LAW-002 — Authority](LAW-002-AUTHORITY.md)
- [Infrastructure — Identity](../07_INFRASTRUCTURE/IDENTITY.md)

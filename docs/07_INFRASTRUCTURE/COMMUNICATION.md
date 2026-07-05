# Infrastructure — Communication

**Classification:** Recommendation  
**Status:** Active  
**Scope:** Channels, protocols, and messaging between agents and systems

## Definition

**Communication infrastructure** provides the channels through which agents and systems exchange information.

## Channel Types

| Channel | Use Case |
|---------|----------|
| Synchronous request/response | Immediate queries, commands |
| Asynchronous messaging | Work queues, background tasks |
| Event broadcast | State change notifications |
| Human notification | Alerts, reports to sovereign |

## Requirements

- Messages are attributable to sender
- Consequential messages are persisted
- Channel selection is documented per workflow

## Related Documents

- [Agent Laws — Communication](../06_AGENT_LAWS/LAW-006-COMMUNICATION.md)
- [Events](EVENTS.md)

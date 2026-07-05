# Infrastructure — Events

**Classification:** Recommendation  
**Status:** Active  
**Scope:** Event bus, pub/sub, and notifications

## Definition

**Event infrastructure** enables publish-subscribe patterns — systems announce state changes; interested parties react without tight coupling.

## Event Properties

- **Type** — What happened
- **Source** — Who emitted it
- **Payload** — Structured data
- **Timestamp** — When it occurred
- **Correlation ID** — Trace across systems

## Requirements

- Event schemas are versioned
- Consumers are documented
- Event retention policy is defined

## Related Documents

- [Rivers](RIVERS.md)
- [Communication](COMMUNICATION.md)

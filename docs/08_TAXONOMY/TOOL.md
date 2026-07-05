# Tool

**Classification:** Law  
**Status:** Active

## Definition

A **tool** is an external or internal utility used by agents and humans to accomplish work. Unlike capabilities, tools are not ecosystem-owned interfaces — they are dependencies on external or packaged utilities.

## Properties

| Property | Description |
|----------|-------------|
| Origin | External vendor, open source, or internal |
| Ownership | Not ecosystem-owned (unless elevated to capability) |
| Replaceability | Should be swappable |

## Examples

- Text editor, compiler, CLI utilities
- Cloud provider consoles
- Third-party APIs used as black boxes

## Distinction: Tool vs. Capability

| Tool | Capability |
|------|------------|
| External or packaged utility | Ecosystem-owned interface |
| Used as-is | Documented contract |
| May not have ecosystem lifecycle | Has owner repository and lifecycle |

## Related Documents

- [Principles — Replaceability](../02_PRINCIPLES/REPLACEABILITY.md)
- [Glossary](../12_GLOSSARY/GLOSSARY.md#tool)

# LAW-001 — Capability Definition

**Classification:** Law  
**Status:** Active

## Text

A **capability** is a reusable function or service exposed by a repository that other repositories, systems, or agents may depend on through a documented interface.

## Requirements

Every capability must have:

1. **Name** — Unique within the ecosystem
2. **Owner repository** — Single canonical implementation
3. **Interface** — Documented inputs, outputs, and errors
4. **Scope** — What it does and does not do
5. **Lifecycle state** — Active, deprecated, or retired

## What Is Not a Capability

- Internal implementation details not exposed externally
- One-off scripts with no reuse intent
- UI components (unless explicitly classified as capability)
- Undocumented functions used by convention only

## Related Documents

- [Taxonomy — Capability](../08_TAXONOMY/CAPABILITY.md)

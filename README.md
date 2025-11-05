# Event Contracts

Source of truth for Kafka event schemas.

## Schemas
- `schemas/lab-event.schema.json` → `lab.events` topic

## Compatibility
We enforce **backward compatibility**.
New fields must be optional or have defaults.
Breaking changes (field removal or renaming) are not allowed.

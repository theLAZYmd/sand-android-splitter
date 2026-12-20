# Documentation & Handover Guide

This folder holds the specification suite written for an executing AI agent to build the project end-to-end.

## Reading Order

1. **[Master Specification](specs.md)** — Goals, scope boundaries, platform/stack decisions, global constraints, and the index of all component specs.
2. **[Architecture Specification](architecture/specs.md)** — Chosen architectural style, layer/module boundaries, state and data flow, error model, and test/build gates.
3. **[Component Specifications](components/README.md)** — Individual `specs.md` files under `components/<component-name>/specs.md` specifying interfaces, behavior, edge cases, and acceptance tests.

## Specification Lifecycle

| Status | Meaning |
| :--- | :--- |
| `DRAFT` | Work in progress; requirements are still being refined. |
| `REVIEW` | Complete draft awaiting final alignment and gap check. |
| `READY_FOR_EXECUTION` | Approved and unambiguous; ready for the executing agent to implement. |

## Authoring Conventions

- **No silent ambiguity:** Use explicit constraints (`MUST`, `SHOULD`, `MUST NOT`) and concrete inputs/outputs.
- **Testable acceptance criteria:** Every component spec should define verifiable behavior and edge cases.
- **Explicit boundaries:** Specify what a component owns and what it must not depend on.

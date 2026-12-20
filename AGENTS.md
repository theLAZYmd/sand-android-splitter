# Project Handover Instructions

> **Handover Status:** `DRAFTING` — Specifications are actively being authored. Do not begin implementation until this status is changed to `READY_FOR_EXECUTION`.

## Entry Point for Executing Agent

This repository is structured around a specification-driven handover workflow. Before writing application code, read the documentation in order:

1. [Documentation Index](docs/README.md) — Reading order, specification conventions, and status definitions.
2. [Master Specification](docs/specs.md) — Project scope, constraints, tech stack, and spec registry.
3. [Architecture Specification](docs/architecture/specs.md) — Architectural style, module boundaries, data flow, and verification gates.
4. [Component Specifications](docs/components/README.md) — Per-component `specs.md` contracts under `docs/components/<component>/specs.md`.

## Execution Rules

- Treat specifications marked `READY_FOR_EXECUTION` as the source of truth.
- If a requirement is `TBD` or ambiguous, stop and surface the gap rather than inventing behavior.
- Respect all dependency boundaries and acceptance criteria defined in `docs/architecture/specs.md` and each component's `specs.md`.

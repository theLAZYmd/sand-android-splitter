# Component Specifications

Each component gets its own subdirectory containing a `specs.md` file:

```text
docs/components/<component-name>/specs.md
```

## Component Registry

| Component | Spec Path | Status | Responsibility |
| :--- | :--- | :--- | :--- |
| `[TBD]` | — | — | Awaiting component breakdown |

---

## Component `specs.md` Template

```markdown
# Component: <Component Name>

- **Status:** `DRAFT`
- **Architecture Reference:** [architecture/specs.md](../../architecture/specs.md)

## 1. Purpose & Responsibility
What this component owns and what it explicitly does not own.

## 2. Public Interface & Contracts
Exact APIs, entry points, data models, events, or CLI/UI contracts.

## 3. Dependencies
- **Internal:** Other components or shared modules it calls.
- **External:** Libraries, system APIs, or platform capabilities.

## 4. Internal Behavior & State
Algorithms, state transitions, threading/async behavior, and invariants.

## 5. Edge Cases & Error Handling
Expected failure modes, recovery behavior, and validation rules.

## 6. Acceptance Criteria & Test Cases
Concrete, verifiable checks the executing agent must implement and pass.
```

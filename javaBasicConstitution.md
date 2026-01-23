# Constitution

This document defines the non-negotiable engineering principles for this repository.
All contributions—human or agentic—MUST comply.

---

## 1) Prime Directive
- The codebase MUST remain correct, secure, readable, and maintainable.
- Changes MUST be traceable to a spec and verified by automated tests.
- If a tradeoff is required, prefer correctness and clarity over speed or cleverness.

## 2) Spec-First Development (Spec Kit)
- Every feature, bug fix, or change MUST start with a spec in `specs/<NNN>-<short-name>/`.
- A spec MUST include:
  - **Goal**: what user value is delivered
  - **Non-goals**
  - **Public surface**: interfaces, endpoints, schemas, configuration keys
  - **Acceptance criteria** (testable)
  - **Edge cases**
  - **Observability**: logging/metrics where relevant
- Implementation MUST follow the spec. If the spec is wrong, update the spec first.

## 3) TDD is Mandatory
- **Non-negotiable:** Test-Driven Development is required for all production code.
- Workflow:
  1. Write/adjust tests to express the acceptance criteria.
  2. Implement the minimal code to pass tests.
  3. Refactor with tests staying green.
- PRs MUST include:
  - Unit tests for business logic
  - Integration tests for I/O boundaries where applicable
- Coverage targets:
  - New/changed production code SHOULD have **>= 90% line coverage** with meaningful assertions.
  - Do not game coverage (assertions must validate behavior, not just execution).

## 4) Fluent Interface (Core Design Principle)
- The library MUST expose a **single fluent interface** for calling both REST and SOAP services.
- The fluent API MUST be:
  - Discoverable (IDE-friendly)
  - Composable (steps can be chained cleanly)
  - Consistent across protocols (REST/SOAP behave similarly in the fluent experience)
- Configuration MUST allow calling any supported service through the same fluent interface.
- No “one-off” client APIs per service unless explicitly specified in a spec.

---

## 5) SOLID + Composition Over Inheritance (Non-Negotiable)
All new code and refactors MUST follow these principles. If a spec implies violating them, the spec MUST be revised.

### SRP — Single Responsibility Principle
- Each class MUST have one primary reason to change.
- “God classes” are prohibited (e.g., classes that parse config, build requests, execute calls, and map responses).
- Separate concerns such as:
  - configuration parsing/validation
  - request building
  - transport execution
  - retries/timeouts
  - response mapping
  - error translation

### OCP — Open/Closed Principle
- The system MUST be extensible without modifying stable, tested core code.
- Adding a new protocol (or auth mechanism, serializer, retry strategy) SHOULD be done by:
  - introducing a new implementation of an interface, or
  - adding a new module, not by editing `core` orchestration logic.
- Prefer “register/adapt” over “if/else by type”.

### LSP — Liskov Substitution Principle
- Any implementation of an interface MUST be substitutable without breaking behavior.
- Implementations MUST honor:
  - method contracts (preconditions not strengthened, postconditions not weakened)
  - exception behavior (do not throw new unexpected runtime exceptions)
  - nullability/optional contracts
- Tests MUST validate that alternative implementations behave consistently (especially REST vs SOAP adapters).

### ISP — Interface Segregation Principle
- Interfaces MUST be small and specific; avoid “fat” interfaces.
- Consumers SHOULD depend only on methods they use.
- Split broad interfaces into focused roles where needed:
  - `RequestBuilder`, `Transport`, `ResponseMapper`, `AuthProvider`, etc.

### DIP — Dependency Inversion Principle
- High-level policies (fluent API + execution orchestration) MUST NOT depend on low-level details (HTTP/SOAP libraries).
- High-level modules depend on abstractions; low-level modules implement them.
- Construction MUST use dependency injection (manual DI is fine).
- Avoid hard-coded instantiation of transport libraries inside `core`.

### Composition Over Inheritance
- Prefer composing behavior via delegates/strategies over subclassing.
- Inheritance is allowed only for:
  - small, stable base types (e.g., shared exception base class), or
  - framework-required constructs (rare; must be documented in spec/PR).
- Avoid deep inheritance hierarchies (guideline: max depth 1, with justification).

### Enforced By Tests & Review
- If a feature

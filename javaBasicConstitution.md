```md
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
- If a feature appears to require violating SOLID/composition, the PR MUST:
  - explain why, and
  - propose a refactor plan in the spec.

---

## 6) Architecture Boundaries
- Separate concerns into clear modules/packages (names can vary, boundaries cannot):
  - `api` (public fluent interface)
  - `core` (execution engine, policies, orchestration)
  - `protocol-rest` (REST adapter implementations)
  - `protocol-soap` (SOAP adapter implementations)
  - `config` (configuration parsing/validation)
- Protocol adapters MUST NOT leak protocol details into the fluent API.
- `core` MUST be framework-light (avoid binding core logic to a specific HTTP/SOAP framework).

## 7) Public API Stability
- Public API changes require:
  - a spec update
  - migration notes (in spec or `CHANGELOG.md`)
  - backward compatibility where feasible
- Public APIs MUST be documented via Javadoc.
- Prefer adding new methods/types rather than breaking changes.

## 8) Error Handling & Resilience
- Errors MUST be explicit, typed, and actionable.
- No silent failures.
- Provide:
  - clear exception hierarchy (e.g., `ServiceCallException`, `ConfigException`)
  - root cause preservation
  - configurable retries/timeouts at the execution layer when specified

## 9) Security & Secrets
- Never log secrets (tokens, passwords, keys, raw SOAP headers with credentials).
- Secrets MUST come from secure sources (env vars, secret managers) and MUST NOT be committed.
- Input validation is required for all externally-sourced configuration.

## 10) Observability
- Key operations SHOULD emit structured logs and provide metrics hooks where specified.
- Correlation IDs SHOULD be supported where possible.
- Logging MUST be minimal by default and configurable by the consumer.

## 11) Code Quality Standards
- Follow the repository build configuration for Java version and toolchain.
- Style rules:
  - Keep methods small and single-purpose
  - Prefer immutability
  - Avoid “clever” code
- Changed code MUST NOT introduce new warnings without justification.

## 12) Dependency Rules
- Minimize dependencies.
- Prefer standard library + well-known, stable libraries.
- Any new dependency requires:
  - justification in the spec
  - license compatibility confirmation

## 13) Definition of Done
A change is “done” only if:
- Spec updated (if needed) and acceptance criteria satisfied
- Tests added/updated and passing in CI
- Public API documented (if changed)
- No new lint/static analysis issues
- The fluent interface remains consistent across REST/SOAP
- SOLID + composition rules are satisfied

---

## 14) Agent Operating Instructions (Copilot Agent)
When working in this repo, the agent MUST:
- Read the relevant spec before changing code
- Implement via TDD (tests first)
- Keep changes minimal and aligned to the spec
- Refactor only with green tests
- Prefer improving clarity over adding abstraction
- If blocked by missing requirements: update the spec first, then continue
```

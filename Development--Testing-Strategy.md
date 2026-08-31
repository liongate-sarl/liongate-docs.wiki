# Testing Strategy

---

## 1. Purpose

This document defines the **standard testing strategy** for engineering teams: how software quality is validated, how regressions are prevented, and how reliable delivery practices are maintained.

It establishes testing principles, test categories, quality gates, and data safety guidelines that apply across projects, so teams don't rely on inconsistent manual validation or unreliable, low-confidence tests.

This document is part of the [Development & Engineering Standards](Development--Index) module.

**Out of scope:** framework-specific testing tutorials, detailed testing tool configuration, individual project test implementation details.

---

## 2. Testing Principles & Objectives

Testing exists to:

- **Prevent regressions** - catch breaking changes before they reach production
- **Ensure deployable software quality** - a passing test suite is a precondition for merge, not an afterthought
- **Improve confidence in releases** - teams should be able to ship without manually re-verifying the whole system
- **Maintain fast feedback cycles** - tests should surface problems quickly enough to fix before context is lost

> [!NOTE]
> These are principles and minimum expectations, not a mandate to test everything exhaustively. Favor valuable tests over exhaustive ones - see [Test Reliability & Maintenance](Development--Testing-Strategy#6-test-reliability--maintenance).

---

## 3. Test Taxonomy

Testing follows a **testing pyramid** approach: more fast, isolated tests at the bottom; fewer slow, broad tests at the top.

| Level                            | Validates                                                                                      |
| -------------------------------- | ---------------------------------------------------------------------------------------------- |
| **Unit Testing**                 | Isolated business logic and components                                                         |
| **Integration Testing**          | Interactions between application components and external dependencies                          |
| **End-to-End Testing**           | Critical user workflows across the complete system                                             |
| **Manual & Exploratory Testing** | Scenarios requiring human evaluation (UX judgment, edge cases automation can't easily express) |

### 3.1 Unit Testing

- **What's tested:** a single function, method, class, or component in isolation
- **Dependencies:** external dependencies (databases, network calls, other services) are mocked or stubbed so the test exercises only the unit's own logic
- **How it's run:** executed on every local save/pre-commit hook where feasible, and always in CI on every PR; should complete in seconds across the whole suite
- **Ownership:** written by the developer alongside the code, in the same PR - not deferred to a follow-up ticket
- **When to reach for it:** business logic, calculations, validation rules, state transitions, edge-case branching - anything with a clear input/output contract

### 3.2 Integration Testing

- **What's tested:** how two or more real components interact - a service talking to its actual database, an API client calling a real (or realistically simulated) downstream service
- **Dependencies:** run against real or containerized dependencies (e.g. a test database via Docker) rather than mocks, so the test catches integration-boundary bugs unit tests can't see (wrong query, serialization mismatch, contract drift)
- **How it's run:** executed in CI on every PR; may run against ephemeral or shared test infrastructure depending on the project
- **Ownership:** written by the developer for any change that crosses a component or service boundary
- **When to reach for it:** database access layers, API-to-API calls, message queue producers/consumers, third-party integrations

### 3.3 End-to-End (E2E) Testing

- **What's tested:** a full user-facing workflow through the real system, from UI (or API entrypoint) through to the underlying services and back
- **Dependencies:** run against a staging-like environment with the full stack deployed; test data is seeded and torn down per run
- **How it's run:** executed in CI on merge to the integration branch and/or before release, rather than on every single commit - these are slower and more expensive than unit/integration tests, so they're reserved for critical paths
- **Ownership:** written for the workflows that matter most to the business (checkout, login, core conversion paths), not for every possible click path
- **When to reach for it:** critical user journeys where a regression would be high-impact - not a substitute for unit/integration coverage of the underlying logic

### 3.4 Manual & Exploratory Testing

- **What's tested:** scenarios that benefit from human judgment - visual/UX quality, unscripted exploration for unexpected behavior, usability, accessibility with assistive technology
- **How it's run:** performed by QA and/or the developer/reviewer while the ticket sits in [Testing](ProjectManagement--Ticket-And-Issue-Workflow#workflow-states), guided by the ticket's acceptance criteria and test plan rather than a fixed script
- **Ownership:** [QA](ProjectManagement--Roles-And-Responsibilities#qa) for structured validation; any team member can do exploratory testing on a staging build
- **When to reach for it:** new UI, ambiguous edge cases not yet worth automating, and as a final sanity check before release - findings that recur should graduate into automated tests over time

---

## 4. Testing Workflows

### Task → Objective → Procedure → Result

**Objective:** tests are written, structured, and executed consistently across projects.

**Procedure:**

1. **Writing and executing tests** - tests are written alongside the code they cover, not deferred to a later ticket; they run locally before a PR is opened and again in CI on every PR
2. **Structuring test cases** - one behavior per test case, descriptive test names, arrange/act/assert (or equivalent) structure
3. **Validating edge cases** - boundary values, empty/null inputs, error paths, and failure modes are covered, not just the happy path
4. **Managing test environments** - tests run against environments that mirror production configuration closely enough to be trustworthy, without using production data (see [Test Data Management](Development--Testing-Strategy#7-test-data-management))

**Result:** test suites that reviewers and CI can trust as a real signal of code health.

---

## 5. Quality Gates

Minimum requirements before code can be merged into a protected branch:

- **Automated test execution** - the full relevant test suite runs and passes in CI
- **Build, lint, and type-check gates** - see [Code Style & Formatting §7](Development--Code-Style-And-Formatting#7-continuous-integration-protection).
- **Coverage expectations** - new code is covered by tests proportionate to its risk and complexity; coverage is a signal, not a target to game
- **CI pipeline requirements** - all required checks pass before a PR is mergeable, per the [Branching Strategy Guide §6](Development--Branching-Strategy#6-quality--repository-standards)

These are **merge** gates, checked by CI on the pull request. They are not the [Definition of Done](ProjectManagement--Ticket-Standards#definition-of-done), which is checked by QA on staging after the change is deployed. A change can clear every gate here and still not be Done.

---

## 6. Test Reliability & Maintenance

- **Identifying flaky tests** - a test that fails intermittently without a code change is flaky and must be flagged, not silently re-run until green
- **Tracking unstable tests** - flaky tests are logged as their own ticket rather than ignored or commented out
- **Resolving test reliability issues** - flaky tests are fixed or quarantined promptly; a growing backlog of ignored flaky tests erodes trust in the whole suite and is treated as technical debt

---

## 7. Test Data Management

- **Avoid production data in test environments** - production data is never copied into development, staging, or CI test environments
- **Use synthetic test data** - test fixtures and seed data are generated or anonymized, not sourced from real user records
- **Protect sensitive information** - no real PII, credentials, or payment data appear in test fixtures, logs, or version control
- **Manage secrets securely** - test environment secrets (API keys, tokens, connection strings) are stored in a secrets manager or CI secret store, never committed or hardcoded in test files

---

## 8. Risks

- **Risk:** teams may interpret testing requirements differently → **Mitigation:** clear definitions and minimum expectations, as documented above
- **Risk:** excessive testing requirements may slow development → **Mitigation:** focus on valuable tests and maintain the testing pyramid approach rather than maximizing every layer
- **Risk:** test data rules may be ignored in development environments → **Mitigation:** enforce security checks and automated validation where possible (e.g. secret-scanning, environment-config linting)

---

---

## 9. Open Points

- [ ] Define what "tests are written and passing" requires per work type - an Epic or a Spike does not meet it the way a Feature does. The [Definition of Done](ProjectManagement--Ticket-Standards#definition-of-done) defers to this page for the answer.
- [ ] Set the coverage expectation in §5 concretely enough to be checkable in CI, or state that it stays a reviewer judgement.

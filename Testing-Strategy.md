```
Microservice stack: Nuxt 3 frontend + backend, 2× Symfony 7 (PHP 8.4) backends, Odoo 18 EE (customized), 
Python FastAPI service (payment). 

GitHub Actions, Docker Compose, PostgreSQL, REST APIs with OpenAPI specs.
```

## Current Situation
- No meaningful automated test coverage across any of the 5 relevant repos.
- No consistent CI-enforced quality gates - regressions ship silently.
- No integration/contract testing between services.
- No E2E coverage of critical user journeys.
- No load/performance testing - breaking points unknown.
- 3–5 developers merging and deploying with no safety net.

## Downsides of Current Situation

| Area | Risk |
|---|---|
| Regressions | Bugs reach production undetected |
| Integration drift | Services evolve independently; no contract tests catch breaking API changes |
| Data issues | No systematic validation of business logic (esp. Odoo customizations) |
| Performance | No visibility into capacity limits or degradation over time |
| Refactoring fear | Devs avoid improving code because nothing verifies it still works |
| Onboarding | New devs have no executable spec of expected behavior |
| High manual work | Go/no-go decision depends heavily on few persons and manual testing |

---

## Target

- ≥80% line/branch coverage on custom code, enforced as a warning for now, hard failure once the team has 2 sprints of stable green pipelines
- Consumer-driven contract/integration testing: schema-based, cheap to set up since the OpenAPI specs already exist
- Playwright E2E covering critical paths in all UIs (shop, Odoo, merchant module)
- k6 load tests on public-facing endpoints, run nightly
  - Defined explicit performance budgets. A budget breach fails the nightly job and opens an issue automatically - it does not block PRs.
- All test types wired into GitHub Actions, coverage reported on every PR
- Add "writing tests and reaching coverage" as part of DoD
  - Explicit Definition of Done for any feature/bugfix PR:
    - Updated/added tests for changed behavior
    - Updated fixtures if data structure changed
    - Bug fixes must include a test that fails before the fix and passes after
- Add static code analysis in the pipeline (decide on SaaS if needed)

### Test Data 
- Decide on pragmatic, understandable, human-readable, easy to extend test data format for all tech-stacks
- DB reset per test run for integration tests
- No production data in tests, synthetic only
- Stage must reset data after merge so that E2E is deterministic

### Test Environment
- Integration/API tests run against short-lived Docker Compose stacks spun up in the GitHub Actions job
- Playwright E2E runs against `Stage`
- No shared state between CI runs
- **No tests on Production!** If we feel the need to validate **anything** on production we need to question our `local`, `develop` and `stage` setup.

---
## Do's and Don'ts

<img width="274" height="264" alt="image" src="https://github.com/user-attachments/assets/d2b81bea-1569-4904-8235-052d9e1f5cf1" />

<img width="344" height="314" alt="image" src="https://github.com/user-attachments/assets/bceba902-1f7e-45b4-8634-e766897034f0" />


### Do
- Prioritize meaningful business-logic tests over chasing a coverage number.
- Follow the testing pyramid: **unit tests are the base**, **API/Integration tests come next**, **E2E tests sit on top and only cover critical (frontend) user journeys**.
- Mock every third-party service / external API at every test level - no test should ever depend on a real external system being up or behaving a certain way.
- Hold test code to the exact same quality as production code: clear naming, well-structured, DRY, easy to read. Sloppy tests are tech debt too.
- Maintain a small set of hand-written, high-quality reference tests per stack/test-type. These are the canonical examples an AI agent (or a new dev) should copy the structure from.

### Don't
- Don't write E2E tests that span multiple services. If the need for cross-service testing arises, treat it as a test-data problem first and fix the fixtures/setup - it is almost never actually an E2E gap.
- Don't use E2E tests to validate API behavior or contracts - that's what integration/contract tests are for. E2E only proves the user journey works end to end.
- Don't write a test purely to hit the coverage threshold. A test that doesn't assert meaningful behavior is worse than no test - it adds maintenance cost without adding safety.


### Mocking Strategy by Test Level
| Level | What's mocked | What's real |
|---|---|---|
| Unit | Everything except the unit under test | Only the unit under test |
| Integration/API | External systems only (third-party APIs, payment gateways, Mollie, email/SMS, etc.) | Own services, DB, internal APIs |
| E2E | Nothing | Everything (real UI, real APIs, real DB on Stage) |
---

## Framework Proposals
*Please update once the decisions are made and in place*

| Service | Unit | Integration/API | Coverage |
|---|---|---|---|
| Nuxt 3 | Vitest + @vue/test-utils | Vitest setup('server') | v8 |
| Symfony | PHPUnit 11 | WebTestCase/ApiTestCase + dama/doctrine-test-bundle | PCOV |
| Odoo | TransactionCase (built-in) | SavepointCase preferred, TransactionCase only where required | coverage.py (custom_addons only) |
| E2E | - | Playwright | - |
| Load Tests | - | k6 | - |
| FastAPI (Payment) | pytest | pytest + httpx.AsyncClient / TestClient | coverage.py |

Odoo note: **Stick to `custom_addons`.** `TransactionCase` re-runs a full transaction per test, which gets slow fast. Use `SavepointCase` (rolls back to a savepoint) for anything that doesn't specifically need transaction-boundary testing.

---

## Pros and Cons

### Pros
- Catches regressions before production, safe to refactor
- Contract tests prevent silent breaking changes between services
- Coverage visibility makes gaps obvious on every PR
- E2E + load tests validate real user journeys and capacity limits
- Phased/incremental approach delivers value early without blocking feature work
- Warning-based coverage gate avoids blocking merges while culture shifts

### Cons
- Significant upfront investment, competing with feature work
- E2E stack in CI is slow and prone to flakiness; needs ongoing maintenance
- Fixed percentage test coverage targets risks incentivizing low-value tests. Developer and reviewer discipline needed!
- Maintaining tests across 5 separate repos with different stacks (PHP, JS, Python) increases long-term maintenance burden
- No hard coverage gate initially means enforcement relies on team discipline, not tooling

### Flaky Test Policy

- We must trust our test runs. Flakyness can not be accepted. Accpeting failing/flaky tests render our test suites useless.
- A test that fails multiple times without a code change is marked `@flaky` and quarantined from the blocking gate
- Quarantined tests get a tracked issue and must be fixed or deleted

---

## Quality Gate for Automated AI Agents
- AI-generated code goes through the exact same CI gates as human PRs
- Block merging if tests are skipped, disabled, or deleted without an explicit human review comment justifying it
- Agents are required to add/update tests for any code they touch - encoded as a repo-level instruction (e.g. AGENTS.md / Cursor rules), not left to individual prompts
- Local pre-flight check (lint + unit tests + patch-coverage) runs before an agent opens a PR, so failures are caught before consuming human review time
- PRs authored primarily by an agent are flagged for mandatory human review before merge

---

## Static Code Analysis
Proposal: start with free, local-first tools (no SaaS commitment) - same command runs on a dev machine and in CI, so there's no drift between what a developer sees locally and what blocks the PR.

| Service | Linter | Formatter | Type/Static Check | Notes |
|---|---|---|---|---|
| Nuxt 3 | ESLint (+ typescript-eslint, eslint-plugin-vue) | Prettier | vue-tsc --noEmit | One `npm run lint` command |
| Symfony | PHP-CS-Fixer (PSR-12) | PHP-CS-Fixer | PHPStan level 6+ | `composer cs-check`, `composer phpstan` |
| Odoo | Ruff | Ruff format | pylint-odoo (Odoo-specific conventions) | Ruff replaces flake8+isort+black in one fast binary |
| FastAPI | Ruff | Ruff format | mypy (strict) | Payment logic benefits most from strict typing |

This can be the answer to the open "decide on SaaS if needed" item: run these local tools first, then only evaluate a paid platform (e.g. SonarQube/Cloud) later if unified dashboards/quality-gate history across languages become a real need - don't default to SaaS before proving out the free option.

## Dependency & secrets scanning
- `npm audit` / `composer audit` in CI
- GitHub secret scanning + Dependabot alerts enabled on all 5 repos
- Container scanning (Trivy) and full SAST later if pipeline and basic test scenario stabalized

---

## CI Pipeline Stages

**On every PR**
```
Lint → Static Analysis → Unit Tests → Integration/API Tests → Coverage Report → Merge → Playwright E2E (critical paths only)
```


**Nightly:**
```
k6 Load Tests → Performance Budget Check → Dependency Audit
Full E2E Suite → Report about failing tests
```


---

## Prerequisites

Before Phase 0 starts, these need to be in place or explicitly decided - otherwise the plan above stalls on discovery work mid-flight.

### Local Development
- Local dev must be easy to set up and runnable across all services - one-command bootstrap per repo, orchestrated from a `dev-env` repo,  no undocumented manual steps beyond copying `.env.example`
- External dependencies removed or mocked locally, same as in CI (see below)

### External Dependencies & CI Environment
- Test-mode/sandbox credentials for every third-party integration (Mollie, email/SMS, etc.) - decide per integration whether CI uses recorded/mocked responses (WireMock, Prism against the OpenAPI specs) or live sandbox calls, not a mix
- Odoo 18 EE licensing confirmed safe for many ephemeral CI containers - verify activation/registration limits with Odoo before building CI around short-lived instances
- Monitor CI compute capacity and cost budgeted (GitHub-hosted vs self-hosted runners)

### Contracts & Data
- Fast, idempotent DB reset mechanism decided per stack (e.g. Postgres template DB/snapshot-restore vs full migration replay) so "reset per run" scales across 5 services
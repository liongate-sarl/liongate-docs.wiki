# Code Style and Formatting Standard

> This document defines the automated code style and formatting enforcement system for the project.
>
> The objective is to establish consistent, automatically enforced code style and formatting standards that guarantee readability, maintainability, and reliable production builds across the entire development lifecycle.

---

# 1. Overview

Modern engineering organizations require a complete, automated style and formatting system to ensure that every code contribution is consistent before it reaches review. Manual enforcement of style conventions does not scale - it consumes senior engineering time on decisions a machine can make deterministically, and it produces inconsistent outcomes across reviewers.

This standard establishes a single source of truth for:

- Code formatting
- Code organization
- Naming conventions
- Type safety
- Framework-specific best practices
- Commit validation
- Pull Request validation
- Production build verification

The governing principle is:

> If a code style or formatting rule can be automated, it must be enforced by tooling instead of manual review discussion.

This approach reduces review friction, protects senior engineering time for architectural and design judgment, and creates a scalable engineering workflow that holds regardless of team size or turnover.

---

# 2. Code Quality Enforcement Architecture

The enforcement workflow consists of four validation layers, each independent and each a hard gate:

```
Developer Coding Standards
      ↓
Local Development Validation
      ↓
Repository Validation
      ↓
Production Deployment Safety
```

No layer is optional, and no layer substitutes for another. Local validation exists to give developers fast feedback; repository-level validation exists because local validation can be bypassed or misconfigured and must never be trusted as the sole gate.

---

# 3. Development Standards

Engineering standards define how code is written and structured. They are documented once, enforced automatically, and not subject to per-PR renegotiation.

## 3.1 Code Formatting

All source files follow a single, non-negotiable formatting style. Rules include:

- Two-space indentation
- Single quotes
- Semicolons
- Trailing commas
- Maximum line width
- Consistent arrow function formatting

Example:

```typescript
const userProfile = {
  name: "Jordan",
  role: "developer",
};
```

---

## 3.2 Import Organization

Imports follow a predictable, enforced structure:

```typescript
// Third-party libraries
import React from "react";
import { z } from "zod";

// Internal modules
import { apiClient } from "@/lib/api";

// Local files
import Button from "./Button";
```

This improves:

- Code readability
- Dependency management
- Navigation speed

---

## 3.3 Naming Conventions

| Element        | Convention            |
| -------------- | --------------------- |
| Components     | PascalCase            |
| Variables      | camelCase             |
| Constants      | UPPER_SNAKE_CASE      |
| Types          | PascalCase            |
| Functions      | camelCase             |
| Boolean values | is / has / can prefix |

Examples:

```typescript
const MAX_RETRY_COUNT = 3;

const userProfile = {};

const isAuthenticated = true;

function createUserAccount() {}
```

---

## 3.4 Code Quality Practices

### Guard Clauses

Preferred:

```typescript
if (!user.isActive) {
  throw new Error("Inactive user");
}
```

Deeply nested conditionals are treated as a code smell and flagged in review.

---

### Immutability

`const` is the default. Reassignment must be justified by an actual mutable-state requirement, not convenience.

---

### Strict Equality

Always:

```typescript
value === 10;
```

Never:

```typescript
value == 10;
```

Loose equality is a defect, not a style preference - it introduces coercion bugs that are expensive to trace.

---

# 4. Automated Code Validation

The linter is the automated first-pass reviewer for every change. It validates:

- Type correctness
- Import ordering
- Framework-specific best practices
- Code complexity
- Naming conventions
- Unused variables
- Unsafe patterns

---

## 4.1 Type System Enforcement

The system rejects:

- Unsafe / unknown-escape-hatch types
- Incorrect imports
- Invalid type assumptions
- Type errors

Invalid:

```typescript
const data: any = response;
```

Required:

```typescript
const data: UserResponse = response;
```

`any` is treated as an explicit, reviewable exception - not a default. Where it is unavoidable, it must be scoped as narrowly as possible and paired with a comment explaining why a proper type could not be derived.

---

## 4.2 Complexity Control

The system enforces:

- Maximum cyclomatic complexity limits
- Reduced nesting depth
- Function-level single responsibility

Complexity limits exist to keep functions reviewable in isolation. A function that requires an author to walk a reviewer through its internal state machine verbally has already failed this standard.

---

# 5. Automatic Formatting Enforcement

Formatting is applied by tooling, not negotiated by humans. Developers do not manually debate spacing, quote style, indentation, or line breaks in review - the formatter is authoritative.

Before:

```typescript
const user = { name: "John" };
```

After:

```typescript
const user = {
  name: "John",
};
```

---

# 6. Local Commit Protection

Validation runs before a commit is permitted to exist:

```
Developer creates commit
        ↓
Formatting validation
        ↓
Lint validation
        ↓
Type validation
        ↓
Commit accepted
```

Any failure halts the sequence:

```
Commit rejected
```

The developer resolves the failure locally before proceeding. This exists to keep the repository's history free of commits that never should have been committable in the first place - it is not a courtesy step, it is a gate.

> [!NOTE]
> Commit messages are required to follow the Conventional Commits specification. Message structure, allowed types/scopes, and examples are defined in the [Commit Message Template](https://github.com/liongate-sarl/liongate-docs/blob/main/Templates/COMMIT_MESSSAGE_TEMPLATE.md) - this document governs code style and formatting gates only and defers to that page for commit message format.

---

# 7. Continuous Integration Protection

Every Pull Request is independently and automatically validated before it is eligible for merge. Local hooks are a convenience; CI is the actual authority, because local hooks can be skipped, disabled, or run against an out-of-date local environment.

## Step 1 - Install Dependencies

Establishes a clean, reproducible environment. No validation step is trusted to run against a developer's local cache.

## Step 2 - Formatting Check

Validates correct formatting and flags any style violation. Runs in check-only mode - CI never silently rewrites a contributor's code.

## Step 3 - Lint Validation

Checks code quality, engineering standards, and framework-specific rules. Zero warnings are tolerated; a warning left unaddressed today is a defect shipped tomorrow.

## Step 4 - Type Validation

Ensures there are no type errors and that application logic is provably safe against the declared type contracts.

## Step 5 - Automated Test Execution

Unit, integration, and end-to-end tests are executed as a required gate. Full test scope, tooling, and coverage expectations are defined separately in the [Testing Strategy](Development--Testing-Strategy) - this document requires the gate to exist; the Testing Strategy document defines what runs inside it.

## Step 6 - Production Build Validation

Confirms the application compiles successfully and can be deployed. A change that fails to build in CI must never reach a reviewer's queue for a substantive review - it should already be blocked.

---

# 8. Related Engineering Standards

This document governs code style and formatting enforcement specifically. It intentionally defers to the following existing standards rather than duplicating their content:

| Concern                                                                         | Governing Document                                                                                                        |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Commit message format (Conventional Commits structure, types, scopes, examples) | [Commit Message Template](https://github.com/liongate-sarl/liongate-docs/blob/main/Templates/COMMIT_MESSSAGE_TEMPLATE.md) |
| Testing scope and strategy (unit, integration, end-to-end coverage and tooling) | [Testing Strategy](Development--Testing-Strategy)                                                                         |

> [!CAUTION]
> If either linked document changes in a way that affects the gates described in Sections 6 and 7 of this standard (for example, a new required commit type, or a new mandatory test suite), update the corresponding gate description here as well. Cross-referenced documents must not drift out of sync.

---

# 9. Engineering Benefits

## Code Quality

- Consistent architecture
- Reduced technical debt
- Improved maintainability
- Better scalability

## Developer Experience

- Faster onboarding
- Higher development confidence
- Faster feedback cycles
- Easier collaboration across contributors

## Team Collaboration

- Shared, unambiguous engineering expectations
- Fewer style discussions in review
- Faster code reviews
- Predictable project structure regardless of author

## Production Reliability

- Broken code is blocked early, not discovered in production
- Type errors are caught before release
- Builds remain stable across environments
- Deployments carry lower risk by construction, not by vigilance

---

# 10. Future Improvements

Recommended next-phase enhancements beyond the current standard:

## Security Validation

- Dependency vulnerability scanning
- Package auditing
- Security checks integrated into CI

## Release Automation

- Semantic versioning
- Automated releases
- Deployment workflow automation

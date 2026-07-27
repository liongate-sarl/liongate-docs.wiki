# 01 - Development Workflow (Operational State Machine)

---

## 1. Purpose

This document defines the **standard development workflow** for the engineering organization.

It establishes how work moves from a **raw idea** to **validated production software**, ensuring:

- Consistency across teams
- Clear ownership and accountability
- High-quality deliverables
- Predictable delivery cycles

This workflow acts as the **operational state machine** governing all engineering execution.

---

## 2. Core Principles

### 2.1 Single Source of Truth

Every unit of work must be tracked as a **structured issue**.

---

### 2.2 Explicit State Transitions

Work progresses through clearly defined lifecycle stages with no ambiguity.

---

### 2.3 Quality-First Execution

No work enters development or production without passing defined quality gates.

---

### 2.4 Flexibility with Governance

Processes and templates can evolve-but must be **agreed upon and standardized per use case**.

---

### 2.5 Environment Consistency

Development, staging, and production environments must behave consistently.

---

## 3. Issue Management Standard

### 3.1 Role of an Issue

An issue represents a **unit of work** and is the **authoritative reference** for:

- Requirements
- Technical scope
- Implementation details
- Validation criteria
- Progress tracking

No work should begin without a properly defined issue.

---

### 3.2 Issue Content Standard

All issues should follow a **structured format** to ensure clarity and completeness.

### Important

The issue template is a **recommended baseline**, not a rigid constraint.

- It **can be adapted** based on the type of work:
  - Feature
  - Bug
  - Technical Task
  - Spike / Research
  - DevOps / Infrastructure

- Any variation must:
  - Be clearly defined
  - Be documented
  - Be **approved by the engineering team**

Once approved, that version becomes the **standard template for that issue type**.

### Objective

This approach ensures:

- Consistency across teams
- Flexibility for different workflows
- High-quality issue definition without slowing execution

### Reference

The full issue structure (Summary, User Story, Context, Acceptance Criteria, Technical Notes, Test Plan, Dependencies, Risks, Definition of Done, Attachments, etc.) is maintained as its own standalone document:

📄 **[Issue Template](https://github.com/liongate-sarl/liongate-docs/blob/main/Templates/ISSUE_TEMPLATE.md)**

All new issues must be created from this template.

---

### 3.3 Commit Message Standard

All commits across LIONGATE repositories must follow the organization's Conventional Commits format, with a ticket-reference footer (`Refs: TICKET-ID`) so every commit is traceable back to its issue on the board.

The full format, commit type table, rules, and a worked example are maintained as their own standalone document:

📄 **[Commit Message Guidelines](https://github.com/liongate-sarl/liongate-docs/blob/main/Templates/COMMIT_MESSSAGE_TEMPLATE.md)**

All commits must be authored according to this template.

---

## 4. Work Lifecycle (State Machine)

All issues must progress through the following lifecycle:

```mermaid
flowchart LR
    A[Ideas] --> B[Inbox]
    B --> C[Triage]
    C --> D[Backlog]
    D --> E[🎯 Ready]
    E --> F[👨‍💻 In Progress]
    F --> G[👥 Code Review]
    G --> H[🔄 Changes Requested]
    H --> F
    G --> I[🧪 QA Testing]
    I --> J[🐞 Bug Fixing]
    J --> G
    I --> K[🚢 Ready for Release]
    K --> L[✔ Done]
    L --> M[✅ Approved]
```

---

## 4.1 Ideas

- **Owner:** Anyone
- **Purpose:** Capture raw ideas or observations

- **Characteristics:**
  - Unstructured
  - Not validated

- **Exit Criteria:**
  - Worth evaluating → Inbox

---

## 4.2 Inbox

- **Owner:** Product / Tech Lead
- **Purpose:** Central intake queue

- **Activities:**
  - Initial filtering
  - Remove duplicates

- **Exit Criteria:**
  - Ready for evaluation → Triage

---

## 4.3 Triage

- **Owner:** Product + Tech Lead
- **Purpose:** Decide relevance and priority

- **Activities:**
  - Evaluate value and feasibility
  - Classify type

- **Exit Criteria:**
  - Accepted → Backlog
  - Rejected → Closed

---

## 4.4 Backlog

- **Owner:** Product
- **Purpose:** Prioritized pool of work

- **Characteristics:**
  - Not yet fully refined

- **Exit Criteria:**
  - Selected for refinement → 🎯 Ready

---

## 4.5 🎯 Ready

- **Owner:** Engineering

- **Purpose:**
  Confirm that the issue is prepared for implementation.

- **Activities:**
  - Review requirements
  - Confirm technical understanding
  - Assign implementation owner

- **Exit Criteria:**
  - Developer starts implementation → 👨‍💻 In Progress

---

## 4.6 👨‍💻 In Progress

- **Owner:** Developer

- **Purpose:**
  Active implementation of the assigned work.

- **Activities:**
  - Code development
  - Local testing
  - Implementation updates

- **Exit Criteria:**
  - Pull Request created → 👥 Code Review

---

## 4.7 👥 Code Review

- **Owner:** Reviewers

- **Purpose:**
  Validate implementation quality before testing.

- **Activities:**
  - Review code changes
  - Discuss improvements
  - Verify standards are followed

- **Exit Criteria:**
  - Approved → 🧪 QA Testing
  - Changes required → 🔄 Changes Requested

---

## 4.8 🔄 Changes Requested

- **Owner:** Developer
- **Purpose:** Address review feedback

- **Activities:**
  - Apply requested changes
  - Update PR

- **Exit Criteria:**
  - Fixes applied → 👥 Code Review

---

## 4.9 🧪 QA Testing

- **Owner:** QA / Product

- **Purpose:**
  Validate that the implementation meets expected behavior.

- **Activities:**
  - Functional testing
  - Regression testing
  - User acceptance validation

- **Exit Criteria:**
  - Passed → 🚢 Ready for Release
  - Failed → 🐞 Bug Fixing

---

## 4.10 🐞 Bug Fixing

- **Owner:** Developer
- **Purpose:** Resolve defects identified during QA

- **Activities:**
  - Fix bugs
  - Add/adjust tests if necessary

- **Exit Criteria (STRICT):**
  - Fix completed → 👥 Code Review

> [!CAUTION]
> All bug fixes must go through **Code Review again** before returning to QA.
> Direct transitions from Bug Fixing → QA Testing are not allowed.

---

## 4.11 🚢 Ready for Release

- **Owner:** Engineering / DevOps
- **Purpose:** Prepare production deployment

- **Activities:**
  - Final validation
  - Release coordination
  - Ensure deployment readiness

- **Exit Criteria:**
  - Deployment executed → ✔ Done

---

## 4.12 ✔ Done

- **Owner:** Engineering

- **Purpose:**
  Confirm successful production deployment.

- **Activities:**
  - Deployment verification
  - Production monitoring

- **Exit Criteria:**
  - Business validation required → ✅ Approved

---

## 4.13 ✅ Approved

- **Owner:** Product / Stakeholders
- **Purpose:** Business validation and closure

- **Activities:**
  - Confirm expected outcome delivered
  - Validate against acceptance criteria

- **Exit Criteria:**
  - Ticket officially closed

---

# 5. Quality Gates

Quality gates define the minimum conditions required before work can move between important lifecycle stages.

They do not represent workflow states. They are validation checkpoints applied during the lifecycle.

### 5.1 Definition of Ready (DoR)

Before entering 👨‍💻 In Progress, an issue must satisfy:

- Clear objective
- Defined scope
- Acceptance criteria available
- Dependencies identified
- Required designs or specifications available
- Technical approach understood

## If these conditions are not met, the issue remains in 🎯 Ready.

### 5.2 Definition of Done (DoD)

Before reaching ✔ Done, the work must satisfy:

- Implementation completed
- Code reviewed and approved
- Automated tests passing
- Documentation updated where required
- Successfully validated in QA
- Successfully deployed

---

### 5.3 Business Approval Gate

Before reaching ✅ Approved:

- Expected outcome confirmed
- Acceptance criteria validated
- Product/stakeholder approval received
- Issue can be officially closed

---

## 6. Lifecycle Governance Rules

### Rule 1 - Status Reflects Reality

Statuses must always represent actual work state.

---

### Rule 2 - Controlled Transitions

Work should follow the lifecycle sequentially unless justified.

---

### Rule 3 - Feedback Loops Are Mandatory

- Code Review ↔ Changes Requested
- QA Testing ↔ Bug Fixing

These loops ensure quality.

---

### Rule 4 - No Premature Completion

- ✔ Done = Technical completion
- ✅ Approved = Business completion

Both are required.

---

### Rule 5 - No Work Without Readiness

No issue enters development without meeting DoR.

---

## 7. Local Development Standards

### 7.1 Containerized Environments

All projects must support:

- Docker / Docker Compose / Dev Containers
- One-command startup

---

### 7.2 Secrets Management

- No secrets in Git
- `.env.example` required
- `.env` ignored
- Use secure storage for real credentials

---

## 8. Outcomes

Adopting this workflow ensures:

- Predictable delivery
- Clear communication across teams
- Reduced technical debt
- High production quality
- Scalable engineering practices

---

## 9. Final Note

This workflow is the **baseline operating system** for engineering.

It defines:

- How work is created
- How it progresses
- When it is considered complete

Strict adherence is required to maintain consistency, quality, and scalability across the organization.

```

```

# LIONGATE Wiki Documentation Structure & Standards

## Purpose

This page documents the standard structure, organization, and maintenance rules for the project documentation wiki.

The goal is to provide developers with a predictable documentation experience by defining:

- How wiki pages should be named
- How documentation should be structured
- How navigation should work
- How developers can discover and contribute to documentation
- How new wiki content should be added and maintained

---

# 1. Wiki Navigation Structure (Sidebar)

## Purpose of the Sidebar

The wiki sidebar (`_Sidebar.md`) acts as the **Table of Contents (TOC)** for the entire documentation system.

It provides developers with a single entry point to access all available documentation pages without manually searching through the wiki.

The sidebar should always contain:

- Main documentation modules
- Module overview pages
- Links to related documentation pages
- A logical reading order for developers

Example structure:

```markdown
# Documentation

## Getting Started

- [Home](Home)
- [Development Overview](Development--Overview)

## Architecture

- [Architecture Overview](Architecture--Overview)
- [System Landscape](Architecture--System-Landscape)

## Development

- [Getting Started](Development--Getting-Started)
- [Branching Strategy](Development--Branching-Strategy)
- [Commit Convention](Development--Commit-Convention)

## Testing

- [Testing Strategy](Testing--Testing-Strategy)
```

---

## How Developers Use the Sidebar

Developers should use the sidebar as the primary navigation system.

The expected workflow is:

1. Open the project wiki
2. Start from the Home page
3. Navigate through the sidebar modules
4. Select the required documentation page
5. Follow related links inside documents when deeper information is required

The sidebar eliminates the need to search manually for documentation pages and ensures developers follow the recommended documentation flow.

---

# 2. Wiki Page Naming Convention

## Standard Format

All wiki documents must follow this naming convention:

```
ModuleName--Page-Name.md
```

### Rules

- Use **PascalCase**
- Use hyphens (`-`) instead of spaces
- Separate the module name and page name using double hyphens (`--`)
- Do not use underscores except for GitHub special pages (`_Sidebar.md`, `_Footer.md`)
- Avoid unclear abbreviations
- Keep names descriptive and meaningful

---

## Examples

Correct:

```
Development--Getting-Started.md

Development--Branching-Strategy.md

Architecture--System-Landscape.md

Testing--Testing-Strategy.md

SEO--Guidelines.md
```

Incorrect:

```
getting_started.md

Development Getting Started.md

development-guide.md

Dev--Start.md
```

---

# 3. Standard Wiki Document Structure

Every wiki document should follow a consistent structure to improve readability.

Recommended structure:

```markdown
# Page Title

## Purpose

Explain why this documentation exists and what problem it solves.

---

## Overview

Provide a high-level explanation of the topic.

---

## Prerequisites

List required knowledge, tools, or permissions before following this documentation.

---

## Main Content

Provide the detailed explanation, steps, examples, and technical information.

---

## Usage / Workflow

Explain how developers should apply this information in their daily workflow.

---

## Troubleshooting

Document common issues and possible solutions.

---

## References

Provide links to related documentation pages.
```

---

# 4. Creating New Wiki Pages

When creating a new documentation page:

## Step 1 — Identify the Module

Determine which documentation category the page belongs to.

Examples:

```
Development
Architecture
Testing
Deployment
Security
SEO
```

---

## Step 2 — Apply the Naming Convention

Create the file using:

```
ModuleName--Page-Name.md
```

Example:

A new deployment guide should be:

```
Deployment--Release-Process.md
```

---

## Step 3 — Add the Required Documentation Structure

Every new page should contain:

- Purpose
- Overview
- Main content
- Workflow or usage instructions
- References

---

# 5. Adding Pages to the Sidebar

A wiki page is not automatically accessible through navigation.

To make a new page available from the sidebar:

## Step 1 — Create the Documentation Page

Example:

```
Development--Environment-Setup.md
```

---

## Step 2 — Update `_Sidebar.md`

Add a link under the correct module.

Example:

Before:

```markdown
## Development

- [Getting Started](Development--Getting-Started)
```

After:

```markdown
## Development

- [Getting Started](Development--Getting-Started)
- [Environment Setup](Development--Environment-Setup)
```

---

## Step 3 — Verify the Link

The sidebar link should:

- Match the wiki file name
- Use the wiki page name without `.md`
- Open correctly when clicked

Example:

File:

```
Development--Environment-Setup.md
```

Sidebar:

```markdown
[Environment Setup](Development--Environment-Setup)
```

---

# 6. Project Setup: Cloning a Project

Before contributing to documentation or development tasks, developers should clone the project repository locally.

## Clone Repository

Example:

```bash
git clone <repository-url>
```

Example:

```bash
git clone https://github.com/company/project-name.git
```

---

## Navigate Into the Project

```bash
cd project-name
```

---

## Install Dependencies

The installation command depends on the project stack.

Examples:

Node.js project:

```bash
npm install
```

or:

```bash
pnpm install
```

---

## Start Development Environment

Example:

```bash
npm run dev
```

or:

```bash
pnpm dev
```

Developers should verify that the project runs successfully before making changes.

---

# 7. Current Page Inventory & Findings

| Page                                 | Status       | Finding                                                | Recommendation                |
| ------------------------------------ | ------------ | ------------------------------------------------------ | ----------------------------- |
| `Home.md`                            | Current      | Contains project introduction, purpose, and navigation | Keep                          |
| `_Sidebar.md`                        | Current      | Main wiki table of contents                            | Maintain and update regularly |
| `Development--Getting-Started.md`    | Current      | Follows documentation standards                        | Keep                          |
| `SEO--Guidelines.md`                 | Current      | Follows naming conventions                             | Keep                          |
| Initial onboarding document          | Outdated     | Replaced by standardized Getting Started page          | Archive or remove             |
| `Development--Branching-Strategy.md` | Needs review | Validate against naming and structure rules            | Review                        |
| `Testing--Testing-Strategy.md`       | Needs review | Confirm alignment with current testing workflow        | Review                        |

---

# 8. Documentation Maintenance Rules

To keep the wiki consistent:

- Every new page must follow the naming convention
- Every page must be added to `_Sidebar.md`
- Every page must follow the standard document structure
- Deprecated pages should be archived instead of deleted immediately
- Sidebar links must be reviewed whenever pages are renamed or removed

---

# 9. Open Points

- [ ] Confirm final documentation modules
- [ ] Review existing pages and rename where required
- [ ] Remove or archive duplicate documentation
- [ ] Validate all sidebar links
- [ ] Complete migration to the new naming convention

---

# 10. Definition of Done

The wiki structure is considered complete when:

- All pages follow `ModuleName--Page-Name.md`
- Sidebar contains all active documentation pages
- Every sidebar link works correctly
- Every document follows the standard structure
- Duplicate documentation has been removed or archived
- Developers can onboard and navigate documentation without assistance

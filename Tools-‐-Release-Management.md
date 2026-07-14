# Tools – Release Management

## Overview

This section documents the tools used during the PALIGO Release Management process. Its purpose is not to explain the complete release workflow, but to provide quick access to the tools, project views, templates and prompts required during release preparation and execution.

# GitHub Copilot Prompts

The following prompts are maintained separately and are used to automate recurring Release Management tasks.

## Release Notes

### Purpose

Generate structured Release Notes from a GitHub Project View TSV export.

### Output

- Grouped by repository
- Features
- Refactorings
- Bug Fixes
- Markdown ready for the Odoo Knowledge Base

### Documentation

> [release-notes-prompt.md](https://github.com/user-attachments/files/29847245/release-notes-prompt.md)

---

## Release Checklist

### Purpose

Generate or prepare Release Checklists based on the current release scope.

### Typical Use Cases

- Create Release Checklists
- Populate included tickets
- Prepare repository-specific checklists
- Validate release scope


### Documentation

> [release-checklist-prompt.md](https://github.com/user-attachments/files/29847283/release-checklist-prompt.md)
> Atm the prompt is not clomplet. You've got to tell gihub copilot to output the result as code so you can easily copy/paste it


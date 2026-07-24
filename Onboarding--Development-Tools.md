# Development Tools

## Purpose

This page documents the development tools that must be set up for new developers during onboarding.

It gives both the **onboarding coordinator** and the **new developer** a clear, consistent guide to the development environment, tools, and access required to start contributing code, so a new developer is productive as quickly as possible.

---

## Overview

Without a standardized development tools guide, new developers may set up inconsistent environments, miss required tooling, or lack the access needed to contribute, delaying their first commit.

This page defines:

- The development tools to install
- The access and configuration required (GitHub, Git, editor, AI agent)
- The local development environment setup reference
- A day-one development environment readiness checklist

---

## Prerequisites

Before setting up development tools, ensure:

- The new joiner's hardware is prepared (see [Hardware & Equipment](Onboarding--Hardware-And-Equipment))
- Required accounts are created (see [Software & Accounts](Onboarding--Software-And-Accounts))
- The developer has GitHub access for the project

---

## Main Content

### 1. Development Tools to Install

| Tool                                        | Purpose                      |
| ------------------------------------------- | ---------------------------- |
| Code editor / IDE (VS Code / Cursor)        | Writing and editing code     |
| Git                                         | Version control              |
| AI development agent                        | AI coding assistant          |
| Container tooling (Docker / Docker Compose) | Local containers             |
| Language runtimes / package managers        | Per-project requirements     |
| Other                                       | Any other required dev tools |

> **Open points:** Confirm the standard code editor / IDE, the AI development agent (tool/provider), and the required language runtimes and versions per project.

### 2. Access & Configuration

**GitHub repository access**

- Request repository access and the required permissions for the project.
- Confirm membership in the correct GitHub team/organization.

> **Open point:** Confirm the repository access request process and required permissions.

**Git configuration**

Set your identity and authentication after installing Git:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@company-domain"
```

- Configure SSH keys (or HTTPS with a token) for authenticating with GitHub.
- Verify access by cloning a project repository.

**Local development environment setup**

- Follow the per-project setup steps (dependencies, environment variables, containers).
- See [Local Development Setup](Onboarding--Local-Development-Setup) for detailed steps.

**Editor extensions / configuration**

- Install the required editor extensions and apply the shared configuration for the project.

**AI development agent setup**

- Install the AI development agent and log in with the approved account/provider.

### 3. Getting Started

- Review the [Development Workflow](Development--Workflow) and [Getting Started](Onboarding--Getting-Started) documentation.
- Complete the day-one development environment checklist below.

### 4. Day-One Development Environment Readiness Checklist

Use this checklist for each new developer:

- [ ] Code editor / IDE installed (VS Code / Cursor)
- [ ] Git installed and configured (name, email, SSH/HTTPS)
- [ ] AI development agent installed and logged in
- [ ] Container tooling (Docker / Docker Compose) installed
- [ ] Required language runtimes / package managers installed
- [ ] GitHub repository access and permissions confirmed
- [ ] Project repository cloned successfully
- [ ] Required editor extensions / configuration applied
- [ ] Local development environment runs successfully
- [ ] Developer able to make a test commit

---

## Usage / Workflow

1. Developer installs the development tools listed above.
2. Developer configures Git and confirms GitHub repository access.
3. Developer sets up the local environment (see Local Development Setup).
4. Developer verifies the setup with a test commit.

---

## Troubleshooting

| Issue                             | Possible Solution                                                       |
| --------------------------------- | ----------------------------------------------------------------------- |
| Cannot clone / push to repository | Confirm GitHub repo access, permissions, and SSH/HTTPS setup.           |
| Local environment won't run       | Check tool versions and follow the per-project Local Development Setup. |
| AI development agent won't sign in | Confirm you are using the approved account/provider.                    |
| Git identity not set              | Re-run the `git config` commands with your name and email.              |

---

## References

- [Hardware & Equipment](Onboarding--Hardware-And-Equipment)
- [Software & Accounts](Onboarding--Software-And-Accounts)
- [Local Development Setup](Onboarding--Local-Development-Setup)
- [Getting Started](Onboarding--Getting-Started)
- [Development Workflow](Development--Workflow)

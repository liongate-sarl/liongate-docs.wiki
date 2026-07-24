# Hardware, Software & Dev Tools

## Purpose

This page documents the hardware, equipment, network connectivity, software, and development tools provided to new team members during onboarding.

It gives both the **onboarding coordinator** and the **new joiner** a clear, consistent list of the physical equipment and network setup issued on day one, so nothing is missed during setup and every new team member receives the same, complete set of equipment and access.

---

## Overview

Onboarding a new team member requires a predictable baseline of equipment, connectivity, and tooling. Without a clear hardware and network list, new joiners may receive incomplete or inconsistent equipment, delaying their first productive day.

This page defines:

- The complete set of hardware and equipment issued on day one
- The network connectivity provided
- The accounts to create and software to install
- The setup order, 2FA, and VPN dependencies
- The development tools, access, and configuration for developers
- Who is responsible for preparing equipment, accounts, and software
- The equipment collection and return process
- Day-one readiness checklists

---

## Prerequisites

Before setting up a new joiner's environment, the onboarding coordinator should ensure:

- The start date and role of the new joiner are confirmed
- Equipment is reserved and prepared ahead of day one
- Network access (Starlink) is available at the working location
- The new joiner has (or will receive) their company email and identity/SSO account

---

## Main Content

### 1. Equipment Provided

Every new team member is issued the following standard equipment on day one:

| Item                    | Provided  | Notes                                          |
| ----------------------- | :-------: | ---------------------------------------------- |
| Laptop + power supply   |    Yes    | Primary work device                            |
| External screen/screens |    Yes    | One or more (quantity to be confirmed)         |
| Mouse                   |    Yes    |                                                |
| Keyboard                |    Yes    |                                                |
| Headset                 |    Yes    | For calls and meetings                         |
| Additional equipment    | As needed | Role-specific items (confirm with coordinator) |

### 2. Network / Connectivity

- **Starlink network** provides internet connectivity at the working location.
- The new joiner is connected to the Starlink network as part of day-one setup.
- Network availability should be verified before the joiner's first day.

### 3. Responsibility for Equipment Preparation

- The **onboarding coordinator** is responsible for preparing and handing over the equipment.
- Equipment must be prepared and tested **before** the new joiner's first day.
- The coordinator confirms the equipment list against this page for each new joiner.

### 4. Equipment Collection / Return Process

**Collection (on joining):**

1. The onboarding coordinator prepares the full equipment set in advance.
2. Equipment is handed over to the new joiner on day one.
3. The new joiner confirms receipt of all listed items.

**Return (on leaving or reassignment):**

1. All issued equipment is returned to the onboarding coordinator.
2. The coordinator checks returned items against the original handover list.
3. Equipment is logged as returned and prepared for reissue.

### 5. Day-One Hardware Readiness Checklist

Use this checklist for each new joiner:

- [ ] Laptop + power supply prepared and charged
- [ ] External screen/screens available and tested
- [ ] Mouse provided
- [ ] Keyboard provided
- [ ] Headset provided
- [ ] Any additional role-specific equipment provided
- [ ] Starlink network connectivity available and tested
- [ ] New joiner has confirmed receipt of all equipment

### 6. Software & Accounts

This section defines the complete set of accounts to create and software to install so a new joiner is fully set up and able to work from day one.

Some accounts (e.g. MS365) must be prepared **in advance** because they take time to become active, and some software depends on earlier steps being completed first (e.g. VPN access before the password manager).

#### 6.1 Accounts to Be Created

| Account   | Purpose                          | Prepare in advance |
| --------- | -------------------------------- | :----------------: |
| MS365     | Email, Office suite, identity    |        Yes         |
| Odoo      | Business / ERP platform          |                    |
| UID       | Identity / VPN access            |        Yes         |
| Bitwarden | Password manager                 |                    |
| GitHub    | Source control                   |                    |
| Other     | Additional work-related accounts |    As required     |

#### 6.2 Software to Install

| Software                | Purpose               | Depends on           |
| ----------------------- | --------------------- | -------------------- |
| MS365 Office            | Productivity suite    | MS365 account        |
| UID Enterprise (VPN)    | Secure network access | UID account          |
| Bitwarden               | Password manager      | VPN access           |
| Signal                  | Secure messaging      | None                 |
| Thunderbird             | Email client          | MS365 account        |
| Other                   | Required work apps    | As required          |

#### 6.3 Pre-Setup Steps (Before Onboarding Day)

These must be completed **before** the new joiner's first day:

1. Create the **MS365** account (allow time for it to become active).
2. Create the **UID** account (required for VPN access).
3. Prepare any other accounts that require lead time to activate.

#### 6.4 Account Naming Conventions

- Email / username follows the standard company format.
- Apply the same convention consistently across all accounts.

> **Open point:** Confirm the official account/email naming convention.

#### 6.5 Setup & Login Order

Because some tools depend on others, follow this order:

1. **MS365:** log in with the pre-created account; set up Office and email.
2. **UID Enterprise (VPN):** install and connect using the UID account.
3. **Bitwarden:** install and log in (requires VPN access).
4. **GitHub:** log in and confirm repository access.
5. **Odoo:** log in to the business platform.
6. **Signal:** install and register for secure messaging.
7. **Thunderbird:** install and configure with the MS365 email account.
8. Install any other required work applications.

#### 6.6 Two-Factor Authentication (2FA)

- Enable 2FA on all accounts that support it (MS365, GitHub, Bitwarden, etc.).
- Use the recommended 2FA method for the organization.

> **Open point:** Confirm the recommended 2FA method.

#### 6.7 VPN Requirement & Dependencies

- The **UID Enterprise VPN** must be connected before accessing internal resources.
- Some tools (e.g. **Bitwarden**) depend on VPN access being available first.

#### 6.8 Responsibility for Account & Software Preparation

- The **onboarding coordinator** is responsible for creating accounts and preparing software ahead of day one.
- Accounts requiring lead time (MS365, UID) must be prepared early to avoid blocking onboarding.

#### 6.9 Day-One Software & Accounts Readiness Checklist

Use this ordered checklist for each new joiner:

- [ ] MS365 account created (in advance) and login verified
- [ ] UID account created (in advance)
- [ ] VPN (UID Enterprise) installed and connected
- [ ] Bitwarden installed and logged in
- [ ] GitHub account access confirmed
- [ ] Odoo account access confirmed
- [ ] Signal installed and registered
- [ ] Thunderbird installed and configured with email
- [ ] Other required work applications installed
- [ ] 2FA enabled on all supported accounts
- [ ] New joiner able to log in to all required tools

### 7. Development Tools

This section defines the development environment, tools, and access required for a new developer to start contributing code, so every developer has the same, complete environment and knows how to get started.

#### 7.1 Development Tools to Install

| Tool                                        | Purpose                      |
| ------------------------------------------- | ---------------------------- |
| Code editor / IDE (VS Code / Cursor)        | Writing and editing code     |
| Git                                         | Version control              |
| AI development agent                        | AI coding assistant          |
| Container tooling (Docker / Docker Compose) | Local containers             |
| Language runtimes / package managers        | Per-project requirements     |
| Other                                       | Any other required dev tools |

> **Open points:** Confirm the standard code editor / IDE, the AI development agent (tool/provider), and the required language runtimes and versions per project.

#### 7.2 Access & Configuration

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

#### 7.3 Getting Started

- Review the [Development Workflow](Development--Development-Workflow) and [Getting Started](Onboarding--Getting-Started) documentation.
- Complete the day-one development environment checklist below.

#### 7.4 Day-One Development Environment Readiness Checklist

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

1. Onboarding coordinator confirms the new joiner's start date and role.
2. Coordinator prepares the full equipment set using the standard list above.
3. Coordinator verifies Starlink network connectivity at the working location.
4. Coordinator prepares accounts requiring lead time in advance (MS365, UID).
5. On day one, equipment is handed over and the day-one hardware checklist is completed.
6. New joiner sets up software and accounts in the defined order (MS365 → VPN → Bitwarden → others).
7. New joiner enables 2FA and confirms login to all required tools.
8. Developers install development tools, configure Git, and confirm GitHub repository access.
9. Developers set up the local environment and verify with a test commit.
10. On leaving/reassignment, equipment is returned and checked against the handover list.

---

## Troubleshooting

| Issue                               | Possible Solution                                                        |
| ----------------------------------- | ------------------------------------------------------------------------ |
| Equipment missing on day one        | Contact the onboarding coordinator to complete the standard set.         |
| Starlink connectivity unavailable   | Verify the network setup and escalate to the responsible coordinator.    |
| Uncertain which items apply to role | Confirm role-specific equipment with the onboarding coordinator.         |
| Returned equipment mismatch         | Cross-check returned items against the original handover checklist.      |
| MS365 account not active on day one | Ensure it is created in advance; escalate to the onboarding coordinator. |
| Bitwarden won't sign in             | Confirm VPN (UID Enterprise) is connected first.                         |
| Cannot access GitHub / Odoo         | Verify the account was created and 2FA is set up correctly.              |
| Cannot clone / push to repository   | Confirm GitHub repo access, permissions, and SSH/HTTPS setup.            |
| Local environment won't run         | Check tool versions and follow the per-project Local Development Setup.  |

---

## References

- [Getting Started](Onboarding--Getting-Started)
- [Local Development Setup](Onboarding--Local-Development-Setup)
- [First Week Onboarding Checklist](Onboarding--First-Week-Onboarding-Checklist)
- [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix)
- [Development Workflow](Development--Development-Workflow)

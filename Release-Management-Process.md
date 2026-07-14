# Release Management Process

## Purpose 

This document describes the standard release management process for the PALIGO Marketplace platform.

Its purpose is to provide a repeatable and transparent procedure for planning, preparing, executing and validating production releases. It serves as the operational handbook for Release Managers and all stakeholders involved in the release process.

## Responsibilities

### Release Manager

The Release Manager is responsible for coordinating the complete release process.

Responsibilities include:

- Planning and coordinating releases
- Defining and maintaining the release scope
- Coordinating Product Management, Development and QA
- Preparing release documentation
- Creating release checklists
- Monitoring release readiness
- Coordinating production deployments
- Tracking release progress and communicating release status
- Coordinating post-release validation

The Release Manager is **not** responsible for:

- Developing software
- Estimating implementation effort
- Solving technical implementation issues
- Reviewing source code
- Making product decisions
- Approving business functionality

# Overview

The PALIGO release process is divided into four major phases:

1. Release Preparation
2. Release Execution
3. Smoke Test & Release Validation
4. Post-Release Follow-Up

Each release is managed through a dedicated GitHub Epic containing all required Stories and Tasks. This ensures that every release follows the same standardized process and that responsibilities are clearly assigned.


# 1. Release Preparation

## Objective

The objective of this phase is to prepare everything required for a controlled production release.

At the end of this phase the release scope must be fully defined, all release candidates identified, the validation checklists prepared and all stakeholders aligned on the upcoming release.

## Task 0 - Create the release structure

The first step of every release is creating the complete release structure in GitHub.

<img width="901" height="547" alt="grafik" src="https://github.com/user-attachments/assets/f3d1d540-25a9-4075-9637-ece6100d3876" />

This is done via GitHub Actions in the repository `marketplace-release-management`.

Workflow:
`Create release issue tree`

Action URL:
https://github.com/3nrg-paligo/marketplace-release-management/actions/workflows/Create-release-issue-tree.yml

To create a new release structure:

1. Open the workflow in GitHub Actions
2. Click **Run workflow**
3. Enter the target release version, for example `1.9.0`
4. Enter the planned release date
5. Adjust responsible names only if a replacement is required
6. Start the workflow

The workflow creates the complete release issue tree automatically.

This includes:
- the release Epic
- the Stories for all release phases
- the related Tasks and sub-tasks
- the parent / child relationships between all created issues

After the workflow has finished, one manual step is still required:

- Assign the created release Epic to the GitHub project `PALIGO Plattform`

This is required because once the Epic is assigned to the correct GitHub project, all related sub-issues are automatically added as well.

The created Epic must also be assigned as a child of:
https://github.com/3nrg-paligo/marketplace-storefront/issues/1638

After creating the Epic, the following Stories must exist:

- Release Preparation
- Release Execution
- Smoke Test & Release Validation
- Post-Release Follow-Up

Each Story contains all required tasks for the corresponding release phase.

> **Note**
>
> The release structure is created via GitHub Actions.
> Manual duplication of template issues is no longer the standard process.
> Manual creation should only be used as fallback if the workflow is unavailable or fails. 
> Reference:
> https://github.com/3nrg-paligo/marketplace-storefront/issues/1638


## Task 1 – Confirm Release Version, Labels and Release Window

### Objective
Define the release type, release version and initial deployment window. This information serves as the foundation for all following release preparation activities.

<img width="670" height="60" alt="grafik" src="https://github.com/user-attachments/assets/5186ef96-d3a8-4cf0-9f85-7b7bba2fd125" />

### Procedure

The first decision is to determine the type of release.

Possible release types:
- **Hotfix Release** → Patch version (`1.7.x`)
- **Feature Release** → Minor version (`1.x.0`)

Once the release version has been defined, create the release labels via GitHub Actions in the repository `marketplace-release-management`.

Workflow:
`Create release labels`

Action URL:
https://github.com/3nrg-paligo/marketplace-release-management/actions/workflows/create-release-label.yml


To create the labels:

1. Open the workflow in GitHub Actions
2. Click **Run workflow**
3. Enter the target release version, for example `1.9.0`
4. Start the workflow

The workflow creates the release label automatically in all configured repositories.

Labels can be checked under:
https://github.com/3nrg-paligo/marketplace-storefront/labels

Finally, agree on a preliminary release window (date and time) with Danilo.

### Result

- Release version has been defined.
- Release labels exist in all required repositories.
- Initial deployment window has been agreed.


## Task 2 – Create the GitHub Release Overview Board

### Objective

Create the central overview for the current release. The Release Overview Board serves as the single source of truth for the current release scope throughout the complete preparation process.

<img alt="grafik" src="https://github.com/user-attachments/assets/65e64d05-24ca-4b13-9bf9-1941b6865bf9" />


### Procedure
Create a new GitHub Project View.
Filter the board using the release label created in Task 1.

Example:

```
label:v1.7.3
```

Every ticket receiving this label will automatically appear on the board.

### Result

- A dedicated Release Overview Board exists.
- All release candidates can be tracked from a single location.

## Task 3 – Review Release Candidates

### Objective

Determine the initial release scope. The purpose of this step is to identify all tickets that are expected to become part of the upcoming release.

<img alt="grafik" src="https://github.com/user-attachments/assets/8b5958b5-2731-4df5-b91d-f5c19203ab54" />

### Procedure

Use the current development overview as the primary source:
https://github.com/orgs/3nrg-paligo/projects/7/views/85

This view shows the tickets that were officially planned and are maintained correctly enough to be considered part of the normal release preparation flow.

Whenever a ticket has been identified as a release candidate, assign the previously created release label. The ticket will then automatically appear on the Release Overview Board.

After reviewing the main development overview, also check the secondary view:
https://github.com/orgs/3nrg-paligo/projects/7/views/86

This secondary view is used as an additional control step. It helps identify tickets that were implemented on short notice or were not maintained cleanly enough in the primary process, but may still be relevant for the upcoming release.

> **Note**
>
> View 85 is the primary source for planned and correctly maintained release candidates.
>
> View 86 is an additional review step and should be checked at the end to catch missing, incomplete, or short-notice tickets.
>
> View 86 does not replace the normal release candidate review.

### Result

- Initial release scope has been identified
- All planned release candidates are visible on the Release Overview Board
- Additional short-notice or incompletely maintained tickets have been reviewed via View 86

## Task 4 – Validate Tickets in Status "Done"

### Objective

Review all completed tickets and confirm that they should become part of the release.

### Procedure

Tickets in status **Done** are generally considered release candidates. Review these tickets and verify that they should be included in the current release. Assign the release label where appropriate.

### Result

- All completed release candidates have been reviewed.
- Relevant tickets have received the release label.


## Task 5 – Align Tickets in Status "Ready for Test"

### Objective

Determine whether tickets currently in testing can realistically become part of the release.

### Procedure
Tickets in **Ready for Test** are not automatically included. Alignment with PM and QA (currently mainly Ulrich) is required. According to the current branching strategy these tickets are already deployed to the Stage environment.

The following questions must be clarified:

- Can QA be completed before the planned release?
- Is the implementation considered stable?
- Are there known risks or open issues?

If testing can realistically be completed before the release, the ticket may still become part of the release.

> [!CAUTION]
> Releasing tickets that have not been tested can cause real damage in the production system.
> Untested changes must therefore never be included by default.
> Any exception requires an explicit and conscious decision.

### Result

- A decision has been made for every ticket in **Ready for Test**.
- The release scope has been updated accordingly.


## Task 6 – Clarify Tickets in Other Statuses

### Objective

Evaluate tickets that have not yet reached a releasable state.

### Procedure

This mainly affects tickets in the following statuses:

- In Progress
- Review
- Blocked
- Question
- Rejected

These tickets are normally **not yet merged into the `develop` branch** and therefore are **not available on the Stage environment**. The Release Manager should contact the responsible developer. The goal is **not** to solve technical problems, but to determine the current delivery status.

Typical questions are:

- Will the implementation be completed before the release?
- Can QA still be completed?
- Are there any blocking dependencies?

Together with Product Management, Development and QA decide whether:

- the ticket becomes part of the current release (assign release label), or
- the ticket is postponed to a future release.

### Result

- The implementation status of all open tickets is known.
- The final release scope can be determined.


## Task 7 – Finalize Release Scope

### Objective

Freeze the release scope on branch level.

At the end of this step, the release branches must exist in all relevant repositories, all approved release candidates must be merged into those branches, and the actual branch content must match the planned release scope from the Release Overview Board.

### Procedure

Before the release scope can be finalized, verify that a release branch (release/x.y.z) has been created in every repository.

After that, the responsible developers must merge the approved release candidates into the corresponding release branches.  
For this, they must take their feature branch and merge it into the new release branch.

Once this is done, verify the actual content of every release branch using **GitHub Compare**.

<img alt="grafik" src="https://github.com/user-attachments/assets/6644af05-899e-45ed-8d14-860ebba91de6" />

For each relevant repository:
- compare the new release branch against the last released version
- review the commits included in the compare view
- identify the ticket numbers from the branch names or commit references
- verify that these ticket numbers match the tickets listed on the Release Overview Board

This comparison must be checked carefully.

Possible outcomes:
- If commits or ticket references are missing, the corresponding developer must merge the missing changes into the release branch
- If additional commits or ticket references appear that are not part of the approved release scope, the corresponding developer must remove or correct them
- Only when the compare result matches the planned release scope can the scope be considered finalized

### Result

- Release branches exist in all relevant repositories
- All approved release candidates have been merged into the corresponding release branches
- GitHub Compare has been checked for all relevant repositories
- The actual release branch content matches the approved release scope
- No further tickets should be added without explicit approval


## Task 8 – Create Release Checklist Structure

### Objective

Prepare the operational release validation documentation. The Release Checklist is the central document used during deployment and smoke testing.

<img alt="grafik" src="https://github.com/user-attachments/assets/6a3d1c46-946f-4d15-ad98-29c413602563" />


### Procedure

Duplicate the existing Release Checklist template. For every relevant repository create the required child checklist.

Update:
- Release version
- Labels
- Milestones
- Parent / Child relationships

Example:
https://github.com/orgs/3nrg-paligo/projects/7/views/71?pane=issue&itemId=180829764&issue=3nrg-paligo%7Cmarketplace-storefront%7C1703

### Result

- The release checklist structure has been created.
- All repository checklists exist.


## Task 9 – Add Included Tickets to the Release Checklist

### Objective

Document exactly which changes are included in the release.
<img alt="grafik" src="https://github.com/user-attachments/assets/8c960f7c-fcc9-4673-a21d-83f1d7fc0057" />

### Procedure

For every repository checklist update the section:

```
Changes included in this release
```

Reference every included GitHub Issue using the following format:

```
- #31
- #44
- #201
```

GitHub automatically creates links to the referenced issues. To speed up this process the Release Overview Board can be exported and processed using AI to group tickets by:

- Repository
- Release Label
- Issue Type

Use the following mapping:

| Change Type | GitHub Issue Type |
|--------------|------------------|
| Feature | Story |
| Bug Fix | Bug |
| Refactoring | Task |

The exported TSV is processed using GitHub Copilot. The current GitHub Copilot prompt is documented separately in the Wiki under:
https://github.com/3nrg-paligo/marketplace-documentation/wiki/Tools-%E2%80%90-Release-Management#release-checklist


### Result

- Every released change is documented.
- The Release Checklist represents the complete release scope.


## Task 10 – Prepare and Publish Release Notes

### Objective
The purpose of the Release Notes is to inform all stakeholders about the changes included in the upcoming release. The Release Notes provide a structured overview of all delivered Features, Refactorings and Bug Fixes and serve as the official release documentation.
<img alt="grafik" src="https://github.com/user-attachments/assets/4a674fc6-2d0b-4276-b29f-687fc3b0b3e6" />


### Procedure

The Release Notes are based on the final release scope determined during the previous preparation steps. Only tickets that are included in the Release Checklists (Task 9) must be considered. The source of truth is the Release Overview Board created during Task 2.

A dedicated Release Notes document must be created for every released version in the Odoo Knowledge Base.
Location:
https://erp.paligo.com/odoo/knowledge/399

Each release receives its own document.
Example:
- Release Notes 1.7.0
- Release Notes 1.7.1
- Release Notes 1.8.0

### Export Release Scope

Export the Release Overview Board using GitHub's built-in export functionality.

<img width="242" height="266" alt="grafik" src="https://github.com/user-attachments/assets/a5311528-75f7-444e-9cc2-417ec2df93e6" />

```
Export view data
```

The exported TSV file serves as the input for generating the Release Notes.

### Generate the Release Notes
The exported TSV is processed using GitHub Copilot. The current GitHub Copilot prompt is documented separately in the Wiki under:
https://github.com/3nrg-paligo/marketplace-documentation/wiki/Tools-%E2%80%90-Release-Management#release-notes


The exported data should be grouped by:

- Repository
- Ticket Type
- Release Version

The current mapping is:

| GitHub Type | Release Notes Section |
|--------------|----------------------|
| Story | Features |
| Task | Refactorings |
| Bug | Bug Fixes |

For every ticket include:
- Ticket number
- Ticket title
- Short description

The Release Notes should contain every change that is part of the current release.

### Handling Ticket Status

Normally only tickets with status **Done** should be included in the Release Notes. Tickets in **Ready for Test** may be included after confirmation by Product Management if they are expected to be completed before the planned release. Special attention is required for tickets that are still in one of the following statuses at the time the Release Notes are created:

- Clarification
- Problems
- Known Issue

In these situations the Release Manager should verify whether a related Bug already exists. If a Feature is intentionally released despite a known limitation, both the Feature and the related Bug should be referenced in the Release Notes so that stakeholders are aware of the known issue.

### Publish Release Notes

After the Release Notes have been reviewed, publish them in the Microsoft Teams channel:
**PALIGO Plattform**

<img alt="grafik" src="https://github.com/user-attachments/assets/61697a01-3cf2-44fb-8242-e28d26eaa377" />


The announcement should contain at least:
- Release version
- Link to the Release Notes
- Known limitations (if applicable)

### Result

- Release Notes have been created.
- Documentation has been published in the Odoo Knowledge Base.
- Stakeholders have been informed about the upcoming release.

## (2. Release Risk Assessment) TBD

### Objective
Evaluate the operational risk of the planned release before starting the production deployment. The Release Manager performs the assessment after the release scope has been finalized but before deployment activities begin. The result of this assessment determines whether the release can proceed or requires additional mitigation.
Release Risk Assessment
│
├── Risiko bewerten
├── Go / No-Go
└── Maßnahmen festlegen


## 2. Release Execution

The objective of this phase is to deploy the prepared release to the production environment in a controlled and reproducible manner. At the end of this phase the production deployment has either been completed successfully or all identified issues have been documented for further investigation.

### Task 1 – Confirm Final Release Execution Window

#### Objective

Agree on the final deployment window and ensure that all required stakeholders are informed and available during the release.

<img width="833" height="221" alt="grafik" src="https://github.com/user-attachments/assets/6c8fb7df-1887-4113-8d53-1978a679ec21" />


#### Procedure

Before the deployment starts, align the exact deployment time with the engineer responsible for executing the deployment. Currently, the deployment window is agreed individually for every release.

The following stakeholders should be informed:

- Product Management
- Danilo
- PALIGO Plattform Microsoft Teams channel

The communication should contain at least:

- Planned deployment time
- Planned release version
- Expected maintenance window (if applicable)

#### Result

- Deployment window has been agreed.
- All stakeholders have been informed.


### Task 2 – Confirm Included Services / Repositories

#### Objective

Determine which repositories actually require deployment. Deploying only affected services significantly reduces deployment time and operational risk.

#### Procedure

Review the release scope and determine which repositories contain released changes. Inform the engineer responsible for the deployment which services need to be deployed.

Example:
A release affecting all repositories may require approximately two hours.
A small hotfix affecting only a single service may only require approximately fifteen minutes.

#### Result

- Required repositories have been identified.
- Deployment scope has been communicated.

### Task 3 – Verify CI / Pipeline Status

#### Objective

Ensure that all repositories are in a deployable state. 

<img alt="grafik" src="https://github.com/user-attachments/assets/4946517a-0899-41c2-9d3b-2806474c86d4" />


#### Procedure

Review the GitHub Actions pipelines of every affected repository.

Verify that:

- all workflows completed successfully
- all required checks are green
- no failed builds remain unresolved

If any pipeline failed, contact Development before continuing.

#### Result

- CI status has been validated.
- All repositories are ready for deployment.


### Task 4 – Verify ArgoCD / Deployment Readiness

#### Objective

Ensure that the deployment infrastructure is operational before starting the production deployment. Note that ArgoCD is only configured for pushes on the branch "develop" beeing deployed on stage environment. 

<img alt="grafik" src="https://github.com/user-attachments/assets/e15a1ec4-f1ba-418c-ba57-d0d227a1d851" />


#### Procedure

Review ArgoCD on stage.

Verify that:

- Stage deployment completed successfully
- No synchronization errors exist
- No application reports a degraded state

If any issues are detected, contact Development before continuing.

#### Result

- Deployment platform is operational.

> TBD A dedicated stage environment, that deploys on pushed on release branches is still in progress. This step is therefore rather optional

### Task 5 – Execute Production Deployment

#### Objective

Start the production deployment.

#### Procedure
Once all previous checks have been completed successfully, inform the responsible deployment engineer that the release may begin. The technical deployment process itself is documented separately in the Deployment documentation.

#### Result

- Production deployment has started.

### Task 6 – Record Deployment Outcome

#### Objective

Document the deployment result for future reference.

#### Procedure

After the deployment has completed, document whether:

- the deployment completed successfully
- problems occurred during deployment
- follow-up actions are required

If problems occurred:

- create corresponding GitHub Issues
- link them to the release if applicable

Finally update the deployment ticket status accordingly.

#### Result

- Deployment outcome has been documented.
- Follow-up work has been tracked where necessary.

## 3. Smoke Test & Release Validation

The objective of this phase is to verify that the production deployment was successful and that the platform remains fully operational. Two different validation activities are performed:

- **Release Validation** verifies the functionality introduced by the current release.
- **Critical Path Validation** verifies that the platform as a whole remains operational after deployment.

If critical issues are identified during either validation, the Release Manager must immediately evaluate whether a rollback is required.


### Task 1 – Create Post-Release Validation Checklist

#### Objective

Prepare the QA documentation for validating the production environment after deployment. The checklist documents the operational validation of the platform after the release has been deployed.

<img alt="grafik" src="https://github.com/user-attachments/assets/5b57510f-3325-42a7-b7f2-deb8c547a3ec" />


#### Procedure

Duplicate the latest Post-Release Validation Checklist.

Example:
https://github.com/3nrg-paligo/marketplace-storefront/issues/2460

After duplication:

- Update the release version.
- Link the checklist to the current Release Validation Story.
- Remove all existing checklist entries and previous test results.

The checklist is then handed over to QA.

Validation scope:

**Hotfix Release**
Only the critical business path needs to be validated.

**Minor Release**
The complete validation checklist should be executed.

Whenever QA discovers an issue:

- create a Bug as a child issue
- document the finding
- continue testing if possible

Once the validation has been completed successfully, close the checklist.

#### Result

- Post-Release Validation Checklist has been prepared.
- QA can begin production validation.


### Task 2 – Execute Release Checklist

#### Objective

Verify that every Feature, Refactoring and Bug Fix included in the release behaves as expected in production.

<img alt="grafik" src="https://github.com/user-attachments/assets/42f6b325-15b6-4b6f-a57a-8fa245e7bd9c" />


#### Procedure

The Release Checklist was created during the Release Preparation phase. QA now validates every change documented in the repository-specific Release Checklists. For every checklist item QA should verify:

- expected behaviour
- implemented functionality
- regression risks

Whenever an issue is identified:

- create a Bug as a child issue
- document the observed behaviour
- link the Bug to the affected checklist

After all checklist items have been completed, close the checklist.

#### Result

- All released changes have been validated.
- All identified defects have been documented.

### Rollback Decision

If either validation identifies a critical issue, the Release Manager must immediately initiate a Go / No-Go assessment. Typical decision criteria include:

- Critical business functionality unavailable
- Checkout or ordering process broken
- Authentication unavailable
- Data integrity risk
- Infrastructure instability

If the identified issue cannot be resolved within an acceptable time frame, the Rollback Process should be initiated. The Rollback Process is documented separately.

### Task 3 – Create Next Hotfix Branch

#### Objective

Prepare the repository structure for future hotfixes.

#### Procedure

Once the release branch has been fully deployed, Development creates the next hotfix branch.

Example:

```
release/1.7.4
```

The branch should be created in every repository to keep the branching strategy consistent, even if no immediate hotfixes are expected.

#### Result

- Next hotfix branch exists in all repositories.


## 4. Post-Release Follow-Up

The objective of this phase is to officially close the release and inform all stakeholders about the final deployment result.

### Task – Post-Release Communication

#### Objective

Communicate the final outcome of the release after deployment and validation have been completed. The purpose of this communication is to confirm whether the release was successful and to inform stakeholders about any remaining issues.

#### Procedure

After all Smoke Tests and Release Validation activities have been completed, publish a final status update in the Microsoft Teams channel:

**PALIGO Plattform**

The message should contain at least:

- Released version
- Confirmation that the deployment completed successfully
- Confirmation that Smoke Tests have been completed
- Any known minor issues (if applicable)
- Links to follow-up Bug tickets (if applicable)

If critical issues occurred or a rollback was required, communicate this immediately together with the next planned actions.

#### Result

- All stakeholders have been informed about the release outcome.
- Any remaining issues have been communicated.
- The release can be considered completed.
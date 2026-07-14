## Feature Development

<img height="450" alt="image" src="https://github.com/user-attachments/assets/b214ab3b-7f84-41fa-a49d-7009b844f604" />

1. Branch: A feature/123 branch is created from develop.
2. Pull Request to develop: The feature branch is merged into develop via a Pull Request.
3. Auto-deploy to QA: The develop branch is automatically deployed to the QA environment.
4. QA Testing:
   1. Not successful — the developer continues working on the feature (back to the Develop step).
   2. Successful — the process moves to the release stage.
5. Pull Request to release: The feature/123 branch is merged into release/X.Y.Z via a Pull Request.
6. Deploy to Production: The release is manually deployed to Production.
7. After deployment: Create release branch: A new release/A.B.C branch is created from release/X.Y.Z.

## Hotfix Scenario

<img height="450" alt="image" src="https://github.com/user-attachments/assets/bad1e5f4-203b-4745-93fe-80f29f45f083" />

1. Branch: A hotfix/123 branch is created from the current release/X.Y.Z.
2. Pull Request to develop: The hotfix is merged into develop via a Pull Request (to keep develop in sync).
3. Auto-deploy to QA: develop is automatically deployed to QA for verification.
4. QA Testing:
   1. Not successful — back to development.
   2. Successful — moves to the release stage.
5. Pull Request to release: The hotfix/123 branch is merged into a new patch release release/X.Y.(Z+1) via a Pull Request, and also into release/A.B.C.
6. Deploy to Production: The patched release is manually deployed to Production.

**For this to work our policy that branches are deleted after merge is removed.**

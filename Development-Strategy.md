
![flow-diagram](https://github.com/user-attachments/assets/401be580-a6ef-416b-ad32-b8981f86d1c9)
https://mermaid.live/ - Put bellow code here to verify.

Here's the Mermaid diagram code that illustrates the described development process, including pre-commit and pre-push hooks, PR creation, auto-deployment, and verification steps:
![image](https://github.com/user-attachments/assets/450493b6-67de-47f3-bd65-dac5ae676f18)
## Description of the Diagram

### Commit Process:

* User adds/updates code changes: Initial code changes made by the developer.
* User commits changes: The developer commits the changes.
* Pre-commit Hook: A hook that runs before committing to check for lint errors.
  1. Pass: If the linting passes, the commit proceeds.
  2. Fail: If there are lint errors, the commit fails, and the user must fix the issues.

### Push Process:

* Push changes: The user pushes the changes to the repository.
* Pre-push Hook: A hook that runs before pushing to ensure test coverage is adequate.
  1. Test coverage >= 85%: If the test coverage meets the threshold, the push is successful.
  2. Test coverage < 85%: If the test coverage is insufficient, the push fails, and the user must fix the tests.

### Deployment Process:

* Raise PR: The user raises a Pull Request (PR) with a proper format and squashes commits.
* Auto-deploy to Netlify: The PR triggers an automatic deployment to Netlify for review.
* Verify UI and functionality: The team verifies the deployed version to ensure everything works as expected.
* Squash and merge PR: The PR is squashed and merged into the main branch.
* Auto-deploy to production: The merge triggers an automatic deployment to the production environment.
* Verify production deployment: The team verifies the production deployment to ensure it's working correctly.

This diagram effectively captures the workflow and helps ensure code quality and smooth deployments. ​
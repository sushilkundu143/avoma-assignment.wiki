`<type>(<scope>): <subject>`

## Types
* feat: A new feature for the user.
* fix: A bug fix for the user.
* docs: Changes to documentation.
* style: Formatting, missing semi-colons, etc.; no production code change.
* refactor: Refactoring production code.
* perf: A code change that improves performance.
* test: Adding missing tests, refactoring tests; no production code change.
* build: Changes that affect the build system or external dependencies.
* ci: Changes to CI configuration files and scripts.
* chore: Other changes that don't modify src or test files.
* revert: Reverts a previous commit.
## Scope
* The scope should be a noun describing a section of the codebase.
* Use hyphens (-) to separate words in the scope (no spaces).
* Example scopes: ui, backend, api, auth-module, login-feature.
## Subject
* Use the imperative mood ("change", not "changed" or "changes").
* No period (.) at the end.
* Example: add new login feature

## Example Commit Messages
Adding a new feature:

`feat(login-feature): add new login feature`

Fixing a bug:

`fix(api-endpoint): correct data fetching issue`

Updating documentation:

`docs(readme): update installation instructions`

Adding a Feature (Commit Example):

`feat(profile-module): add user profile editing feature`


By following this format, your commit messages will be clear, consistent, and informative, making it easier for you and others to understand the changes made to the codebase.
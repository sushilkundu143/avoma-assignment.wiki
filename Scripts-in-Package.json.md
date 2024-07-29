Here's a detailed explanation of the provided scripts and configurations in your package.json for the GitHub wiki page:

## npm Scripts
* dev: Starts the development server using Vite.

`npm run dev`


* build: Compiles TypeScript files and then builds the project using Vite. This involves two steps:

  1. tsc -b: Builds the TypeScript project with incremental compilation.
  2. vite build: Bundles the project for production.


 `npm run build`

* lint: Runs ESLint to check TypeScript (.ts) and TypeScript React (.tsx) files for linting errors. It also ensures that there are no unused eslint-disable comments and sets the maximum number of allowed warnings to zero.

`npm run lint`


* preview: Serves the production build locally for previewing.

`npm run preview`


* test: Runs the Jest testing framework to execute test cases.

`npm run test`


* tsc: Checks TypeScript types without emitting any output files.

`npm run tsc`


* test:watch: Runs Jest in watch mode, re-running tests on file changes.

`npm run test:watch`


* test:coverage: Runs Jest and generates a code coverage report.

`npm run test:coverage`


* deploy: Deploys the contents of the dist directory to GitHub Pages using the gh-pages package.

`npm run deploy`


* lighthouse: Runs a Lighthouse audit on the local server running on port 3000, using a custom configuration file. The results are output as an HTML report.

`npm run lighthouse`


* prepare: Automatically runs the Husky installation script, setting up Git hooks. This is typically run after dependencies are installed.

`npm run prepare`


* prepush: Runs tests with coverage before pushing changes to the remote repository.

`npm run prepush`


## Husky Configuration
* pre-commit: This hook runs lint-staged before committing. It ensures that all staged files pass the defined linting rules.
* pre-push: Runs npm prepush (which in turn runs tests with coverage) before pushing to the remote repository.


## lint-staged Configuration
* *.{ts,tsx}: Specifies that linting should be run on all staged TypeScript and TypeScript React files (.ts and .tsx). The associated commands are:
  1. npm run lint: Lints the staged files.
  2. git add: Adds the fixed files back to the staging area.

This setup ensures code quality and consistency by automatically running linters, type checks, and tests at various stages of the development workflow, particularly before commits and pushes. It also facilitates automated deployment and auditing, making the development process more efficient and reliable.
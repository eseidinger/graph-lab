# Coding Guidelines

These rules apply to changes throughout the repository. For functional changes, also read the relevant documentation under `docs/` and the project overview in `README.md`.

## Project structure and code

- The repository uses npm workspaces: `apps/api` contains the Fastify API and Apache AGE access, `apps/web` contains the React/Vite UI, and `e2e` contains Playwright tests.
- Use Node.js 24 and install dependencies from the repository root with `npm ci`. Run the commands below from the root as well.
- Write new application code in TypeScript and follow the existing `strict` TypeScript settings. Use concrete types instead of `any` and validate inputs at API and database boundaries.
- Keep HTTP routes, AGE-specific database access, and UI state in their existing layers. New store-specific logic does not belong in React components.
- Follow neighboring files for naming, imports, and formatting. Avoid unsolicited reformatting and changes to generated files (`dist/`, `node_modules/`, test reports).
- Add appropriate tests for behavior changes and update affected documentation or examples.
- Write and maintain documentation in English.

## Tests

- `npm test` runs the API unit and route tests and the web component tests. Run it after code changes.
- `npm run test:age` runs tests against a real Apache AGE database. `AGE_TEST_DATABASE_URL` must point to a running test database. Run these tests for changes to AGE access, Cypher processing, or migrations; use a disposable database because the tests may create or modify data.
- `npm run test:e2e` runs the Chromium flow with mocked API responses. Install Chromium once with `npx playwright install chromium` if needed. Run the flow for changes to the UI or query flow. Playwright starts the web development server itself.
- Place API tests under `apps/api/tests/`, AGE integration tests under `apps/api/integration/`, web tests under `apps/web/tests/`, and browser tests under `e2e/`. Test observable behavior and error cases rather than mirroring implementation details.

## Lint, types, and build

- `npm run lint` checks the API, web, E2E, and Playwright configuration with ESLint.
- `npm run check` includes lint and TypeScript checks for all workspaces. Run it before completing any code change.
- `npm run build` builds the API and web bundle. Run it for changes to build configuration, dependencies, API/web integration, or delivery.
- Fix new lint, type, and test errors before completing a change. Report checks that could not be run, why, and any alternatives already performed.

## Completion

Briefly describe the change and report the checks actually run and their results. CI in `.github/workflows/build.yml` also runs AGE integration tests, the build, and Playwright.

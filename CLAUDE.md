# CLAUDE.md

## Project overview

This is a Playwright + TypeScript test automation project covering UI and REST API tests.

- UI tests: `tests/ui-tests/`
- API tests: `tests/api-tests/`
- Page objects: `pages/`
- Shared Playwright fixtures: `fixtures/`
- Test data: `data/` and `testData/`
- Shared helpers/wrappers: `utils/`, `wrapper/`
- Environment configuration: `env-files/`

## Setup

Install dependencies:

```powershell
npm install
npx playwright install
```

Do not commit real credentials or `.env.*` secrets. Environment files should expose the variables used by the test suite, for example `BASE_URL`, `API_BASE_URL`, `User_Name`, and `Password`.

## Running tests

The default environment is `stag` because `playwright.config.ts` falls back to `env-files/.env.stag`.

Common commands:

```powershell
npm run test_stag
npm run test_preprod
npm run test_stag_cr_hd
npm run test_stag_fr_hd
npm run test_stag_api
npm run test_stag_ui_cr_hl_api_novisual
```

Useful direct commands:

```powershell
npx playwright test tests/ui-tests/login-details.spec.ts --project=chromium
npx playwright test --project=apiTest
npx playwright test --grep="@visual" --project=chromium
npx playwright test --last-failed
npx playwright test --ui
```

Set `ENV_NAME` explicitly when running direct commands:

```powershell
cross-env ENV_NAME=preprod npx playwright test --project=chromium
```

## Test projects

`playwright.config.ts` defines:

- `Setup`: runs `tests/ui-tests/global.setup.ts`
- `chromium`: desktop Chromium UI tests with setup dependency and stored auth state
- `firefox`: desktop Firefox UI tests with setup dependency and stored auth state
- `apiTest`: tests from `tests/api-tests/` using `API_BASE_URL`

UI projects share `playwright/.auth/auth.json` unless a test explicitly clears `storageState`, as seen in login negative tests.

## Architecture and conventions

### Fixtures

Use the composed fixtures from `fixtures/hooks-fixture.ts` in tests when possible. `pom-fixtures.ts` provides page-object fixtures such as `loginPage`, `dashboardPage`, `userPage`, `leftNavigationPage`, and `pimPage`.

Prefer importing `test` and `expect` from `fixtures/hooks-fixture.ts`, rather than directly from `@playwright/test`, for suite-wide fixtures and hooks.

### Page objects

Keep locators and user-facing actions in `pages/*.ts`.

- Use Playwright locators: `getByRole`, `getByText`, and `getByTestId` where available.
- Store the `Page` instance in the page object.
- Expose Locators as getters when state is dynamic.
- Keep assertions in spec files, not page objects, unless the assertion is intrinsic to a reusable page behavior.
- Group navigation and interactions by feature; avoid assertions in low-level helpers.

### Tests

- UI specs belong in `tests/ui-tests/`.
- API specs belong in `tests/api-tests/`.
- Reuse JSON test data from `data/` and `testData/`.
- Use `test.describe`, tags such as `@UAT` and `@visual`, and Playwright's `expect` APIs consistently.
- Keep tests independent. The UI setup project is responsible for authentication state.

### API tests

- Use `request` fixtures and `baseURL` from `API_BASE_URL`.
- Use `CommonApiUtils` for shared API operations and response handling.
- Do not hardcode authentication tokens or credentials in `playwright.config.ts` or specs.

### Utilities

- `utils/CommonUtils.ts`: general-purpose shared helpers.
- `utils/CommonApiUtils.ts`: API helpers.
- `wrapper/playwrightWrapper.ts`: Playwright action wrapper utilities.
- `wrapper/assert.ts`: assertion helpers.

Avoid adding new abstractions unless they remove meaningful duplication across several tests.

## Configuration

Key settings in `playwright.config.ts`:

- Test directory: `tests/`
- Default timeout: 30 seconds
- Expect timeout: 30 seconds
- Parallel execution: disabled (`fullyParallel: false`)
- CI retries: 2
- CI workers: 1
- Trace, screenshot, and video are retained for failed tests as configured
- HTML reports open only when explicitly requested
- JUnit output: `test-results/junit-report.xml`

## Generated and runtime files

Do not hand-edit generated reports or artifacts.

- `playwright-report/`: HTML report output
- `test-results/`: screenshots, traces, videos, and JUnit reports
- `playwright/.auth/auth.json`: generated UI authentication state

## When making changes

1. Inspect the nearest existing spec or fixture before creating a new pattern.
2. Make the smallest change that belongs to the owning page object, fixture, utility, or spec.
3. Run the narrowest relevant Playwright project/spec first.
4. Use stable role/text locators and avoid brittle XPath or CSS chains.
5. Update test data instead of embedding repeated values in specs.
6. Never change shared setup or configuration without checking all Chromium, Firefox, and API test paths.
7. Check for artifacts under `test-results/` after failures; use the HTML report or trace for diagnosis.

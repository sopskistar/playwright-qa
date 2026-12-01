# Playwright QA Automation

A Playwright and TypeScript browser-automation practice project against [SauceDemo](https://www.saucedemo.com/). It exercises login behavior, product sorting, and cart flows; it is **not** an application backend or an authentication-service implementation.

## Project overview and coverage

- **Authentication:** valid-user login, locked-out account, and invalid credentials.
- **Products:** product interaction and ascending-price sorting.
- **Cart:** add a product, inspect the cart, and verify the expected item.
- **Framework:** Node.js, TypeScript, `@playwright/test`.
- **Browser projects configured:** Chromium, Firefox, and WebKit.
- **Previously documented full test run:** 30 passed, 0 failed, 0 flaky, 0 skipped, approximately 45 seconds. This is the README's reported checkpoint, **not a fresh run verified by this documentation update**.

## Authentication: components and request flow

**This repo tests SauceDemo's visible login outcomes; it does not own or implement SauceDemo's authentication backend.**

1. A Playwright `page` opens `https://www.saucedemo.com/`.
2. Browser locators fill `[data-test="username"]` and `[data-test="password"]`.
3. Clicking the **Login** button lets the **SauceDemo website** process the form; its network requests and server-side validation are not intercepted or inspected by this suite.
4. Successful login is asserted by the browser URL matching `inventory.html` and, in `tests/login.spec.ts`, the page heading **Products**.
5. Locked-out and invalid-user scenarios assert that `[data-test="error"]` appears with the expected error text.
6. Other tests repeat the form-login step before checking catalog/cart actions. `tests/helpers.ts` provides a reusable `loginAsStandardUser(page)` helper.

### Relevant code

```ts
await page.goto('https://www.saucedemo.com/');
await page.locator('[data-test="username"]').fill('standard_user');
await page.locator('[data-test="password"]').fill('secret_sauce');
await page.getByRole('button', { name: 'Login' }).click();
await expect(page).toHaveURL(/inventory.html/);
```

**Credentials and tokens:**
- The test source contains SauceDemo's **public demonstration credentials** (`standard_user` / `secret_sauce`) and separate negative-test values (`locked_out_user`, `invalid_user`, `wrong_password`). These are demo fixtures, **not production credentials**.
- The test files do **not** use `process.env` for login credentials or read a password from a secret manager. The `playwright.config.ts` file contains commented-out `dotenv` setup; that is not an active credential-loading mechanism.
- The test code does **not** request, parse, store, refresh, or attach OAuth/JWT/access tokens; it does not save Playwright `storageState` or manually manage cookies. The SauceDemo site's **internal session/cookie or token implementation cannot be established from these tests**.
- Do not substitute actual personal credentials into tracked test files. If extending this project, inject non-demo secrets via environment variables or CI secrets, and never log them.

**Primary evidence:** [Login tests](tests/login.spec.ts) · [Login helper](tests/helpers.ts) · [Other user journeys](tests/example.spec.ts) · [Playwright configuration](playwright.config.ts).

## Running the suite

```bash
npm ci
npx playwright install --with-deps
npx playwright test
```

The configuration runs browser projects in Chromium, Firefox, and WebKit; on CI it uses one worker and up to two retries, with HTML reports and tracing on first retry.

## CI and Cloud/DevOps scope

A [GitHub Actions workflow](.github/workflows/playwright.yml) is configured for pushes and pull requests targeting `main` or `master`. It checks out the repository, installs Node.js and dependencies, installs Playwright browsers, runs `npx playwright test`, and uploads the Playwright report artifact for up to 30 days.

**What it demonstrates:** Local and workflow-configured browser testing, test assertions, cross-browser project configuration, and reproducible QA practice.

**What it does not demonstrate:** A custom identity provider, direct API-auth tests, token-lifecycle validation, an application deployment, cloud infrastructure ownership, 24/7 monitoring, or disaster recovery. A workflow configuration exists, but specific GitHub Actions run outcomes should be verified in the repository's **Actions** tab before claiming successful CI execution.

```mermaid
flowchart LR
  A[GitHub push / PR] --> B[GitHub Actions test job]
  B --> C[Playwright tests]
  C --> D[Chromium / Firefox / WebKit]
  D --> E[SauceDemo public website]
```

**Project files:** [Test suite](tests/) · [Playwright config](playwright.config.ts) · [Workflow](.github/workflows/playwright.yml).

## Related QA practice

For **API test design and Postman assertions, Jira bug reports, and AWS learning labs**, see the separate [qa-practice portfolio](https://github.com/sopskistar/qa-practice). This Playwright repository demonstrates **code-based browser UI automation**, whereas `qa-practice` demonstrates **Postman Collection Runner API assertions and manual Jira-reported interface testing**. Neither repository should be presented as production operations experience.

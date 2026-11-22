# Playwright QA Automation

A UI automation testing project built with Playwright and TypeScript.

## Project Overview

This project demonstrates automated end-to-end testing of the SauceDemo web application.

The test suite covers authentication, product functionality, sorting, and shopping cart workflows.

## Test Coverage

### Authentication
- Valid user login
- Locked-out user login
- Invalid credentials

### Products
- Product sorting by price
- Product interactions

### Shopping Cart
- Add product to cart
- Verify product appears in cart
- Cart validation

## Test Framework

- Playwright
- TypeScript
- Node.js

## Browsers Tested

- Chromium
- Firefox
- WebKit

## Test Results

Latest full test run:

- **30 tests passed**
- **0 failed**
- **0 flaky**
- **0 skipped**
- Execution time: approximately 45 seconds

## Project Structure

```text
playwright-qa/
├── .github/
│   └── workflows/
├── tests/
│   ├── cart.spec.ts
│   ├── example.spec.ts
│   ├── helpers.ts
│   ├── login.spec.ts
│   └── products.spec.ts
├── .gitignore
├── package.json
├── package-lock.json
└── playwright.config.ts

---

## Cloud Engineering & DevOps

*Evidence-based project scope. This section is deliberately explicit when an app is a scaffold, learning lab or local QA project.*

### Cloud platforms
- Local Playwright QA project; it is a browser automation suite, **not** a separately hosted cloud application.

### DevOps & CI/CD
- TypeScript/Playwright tests cover SauceDemo login, sorting, cart and negative cases.
- Repository contains a GitHub Actions folder; use the Actions run record to substantiate any automatic CI execution.

### Networking & API engineering
- Browser automation exercises HTTP-backed user journeys; no custom backend API or production DNS configuration is claimed.

### Monitoring & reliability
- Reported cross-browser test run covers Chromium, Firefox and WebKit, with 30 passing tests at the documented checkpoint.
- Failure triage and test reproducibility are transferable QA skills, not proof of 24/7 service monitoring.

### Architecture & infrastructure diagram

```mermaid
flowchart LR
  G[GitHub workflow config] --> T[Playwright tests]
  T --> C[Chromium]
  T --> F[Firefox]
  T --> W[WebKit]
  C --> S[SauceDemo test site]
```

**Deployment:** Local/CI test automation — no hosted business application

**Technical documentation:** [Test suite](tests/) · [Playwright config](playwright.config.ts) · [Workflows](.github/workflows/).

**Limitations:** Do not present automated UI tests as cloud infrastructure ownership.

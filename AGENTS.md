# AGENTS.md — Playwright TypeScript Automation

This file instructs AI agents (Claude Code, Copilot, Codex, etc.) how to work with this repository.

## Project Overview

End-to-end and API test suite for [automationexercise.com](https://automationexercise.com) built with Playwright + TypeScript. Covers UI smoke tests, regression flows, and REST API validation.

**Stack:** Playwright · TypeScript · Node.js · GitHub Actions

---

## Repository Layout

```
playwright-ai-automation/
├── playwright.config.ts       # Central Playwright configuration
├── globalSetup.ts             # One-time login → saves storageState
├── .env                       # Local secrets (never commit)
├── .env.example               # Template for required env vars
├── tsconfig.json
│
├── src/
│   ├── pages/                 # Page Object Models (one class per page)
│   ├── api/                   # ApiClient wrapping /api/* endpoints
│   ├── fixtures/              # Custom Playwright fixtures (auth, pages)
│   └── utils/                 # testData.ts, helpers.ts
│
├── tests/
│   ├── smoke/                 # @smoke — fast, Chromium-only
│   ├── regression/            # @regression — full cross-browser
│   └── api/                   # REST API assertions
│
├── test-data/
│   └── users.json             # Static, non-secret test fixtures
│
└── .github/workflows/
    └── playwright.yml         # CI: smoke on push, regression on PR
```

---

## How to Run Tests

```bash
# All tests
npx playwright test

# Smoke suite only (~90s, Chromium)
npx playwright test --grep @smoke

# Regression suite
npx playwright test tests/regression/

# API tests
npx playwright test tests/api/

# Single spec
npx playwright test tests/smoke/login.smoke.spec.ts

# Open HTML report after a run
npx playwright show-report
```

**Required env vars** (copy `.env.example` → `.env` and fill in):

```
BASE_URL=https://automationexercise.com
TEST_USER_EMAIL=
TEST_USER_PASSWORD=
TEST_USER_NAME=
```

---

## Agent Rules

### General
- Always read `playwright.config.ts` before touching test config — `baseURL`, reporters, and project names are defined there.
- Never hardcode `https://automationexercise.com` in test files; use `baseURL` from config or `process.env.BASE_URL`.
- Never commit `.env` or `auth/storageState.json`.

### Writing Tests
- Import `test` and `expect` from `src/fixtures/fixtures.ts`, not directly from `@playwright/test`.
- Use the Page Object from `src/pages/` — do not interact with the DOM directly in spec files.
- Keep all selectors inside POM classes. Prefer `getByRole`, `getByLabel`, `getByTestId` over CSS/XPath.
- Never use `waitForTimeout` — use `waitForURL`, `waitForSelector`, or rely on Playwright's auto-wait.
- Each test must be fully independent: no shared mutable state between tests.
- Never assert inside POM methods; assertions belong in spec files only.

### Page Objects
- One class per page or major component, located in `src/pages/`.
- `BasePage.ts` is the base class — extend it for every page.
- Constructor receives `Page`; locators are declared as `readonly Locator` properties.
- Export every page class from `src/pages/index.ts`.

### Fixtures
- Auth-dependent tests use the `authenticatedPage` fixture (loads `storageState`) — no repeated UI login.
- Unauthenticated tests explicitly set `storageState: undefined` in their project config or fixture.

### API Tests
- Use the `request` fixture or `src/api/ApiClient.ts` for all HTTP calls.
- Always assert both `response.status()` and the response body shape.
- Use `POST /api/createAccount` + `DELETE /api/deleteAccount` for test user lifecycle in registration tests.

### Test Data
- Static data lives in `test-data/users.json` and `src/utils/testData.ts`.
- Dynamic/unique data (e.g., email addresses) uses `@faker-js/faker`.
- Secrets (passwords, tokens) come from environment variables — never inline them.

### CI
- Smoke suite runs on every push; regression suite runs on pull requests.
- All runs upload `playwright-report/` as a GitHub Actions artifact.
- `workers: 1` on CI to avoid resource contention.

---

## Available API Endpoints (automationexercise.com)

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/productsList` | All products |
| GET | `/api/brandsList` | All brands |
| POST | `/api/searchProduct` | Search by `search_product` param |
| POST | `/api/verifyLogin` | Authenticate (`email`, `password`) |
| POST | `/api/createAccount` | Register new user |
| PUT | `/api/updateAccount` | Update user details |
| DELETE | `/api/deleteAccount` | Remove account |
| GET | `/api/getUserDetailByEmail` | Fetch user by `email` param |

---

## Playwright MCP (Claude Code CLI)

When working with Claude Code CLI, the Playwright MCP server is configured in `.claude/mcp_config.json`:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

Use the `playwright-cli` skill for browser automation tasks and the `skill-automation.md` reference for generating POMs, fixtures, and test cases.

---

## Do Not

- Do not modify `node_modules/`.
- Do not use `page.waitForTimeout()`.
- Do not assert inside POM methods.
- Do not commit `.env`, `storageState.json`, or any credentials.
- Do not push directly to `main` without CI passing.

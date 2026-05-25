# Playwright TypeScript QA Skill

Use this skill whenever the user wants to write, generate, or improve Playwright TypeScript test cases. Triggers include: writing UI or end-to-end tests, creating Page Object Models (POM), setting up fixtures, writing API tests, configuring CI pipelines for test reports, or scaffolding a new Playwright TypeScript project with MCP and Claude Code CLI. Always use this skill when the user mentions Playwright, POM, test automation, fixtures, API testing, or CI test reporting — even if they don't say "Playwright" explicitly and are just asking to "write automated tests" or "set up test infrastructure".

A skill for generating production-quality Playwright TypeScript test suites, including Page Object Models, fixtures, API tests, and CI-ready HTML reports — using Claude Code CLI and MCP.

---

## Project Structure

Always scaffold the project with this structure:

```
playwright-project/
├── tests/
│   ├── e2e/                  # End-to-end UI tests
│   ├── api/                  # API tests
│   └── fixtures/             # Shared fixtures
├── pages/                    # Page Object Models
├── utils/                    # Helpers and constants
├── playwright.config.ts      # Playwright configuration
├── package.json
└── .github/
    └── workflows/
        └── playwright.yml    # CI pipeline
```

---

## Step 1 — Project Initialization (CLI)

Run these commands in the terminal (Claude Code CLI will handle this if you describe the project):

```bash
npm init -y
npm install -D @playwright/test typescript ts-node
npx playwright install
npx tsc --init
```

`playwright.config.ts` base:

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [
    ['html', { outputFolder: 'playwright-report', open: 'never' }],
    ['list']
  ],
  use: {
    baseURL: process.env.BASE_URL || 'https://your-app.com',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox',  use: { ...devices['Desktop Firefox'] } },
  ],
});
```

---

## Step 2 — Page Object Model (POM)

Every page gets its own class. Keep selectors and actions together; assertions stay in the test.

Template — `pages/LoginPage.ts`:

```typescript
import { Page, Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput    = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');
    this.submitButton  = page.getByRole('button', { name: 'Sign in' });
    this.errorMessage  = page.getByTestId('error-message');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}
```

Rules for POMs:
- One class per page or major component
- Use `getByRole`, `getByLabel`, `getByTestId` — avoid CSS selectors when possible
- Methods perform actions only; never assert inside POM methods
- Export all page classes from `pages/index.ts`

---

## Step 3 — Fixtures

Fixtures share setup/teardown logic across tests.

`tests/fixtures/index.ts`:

```typescript
import { test as base } from '@playwright/test';
import { LoginPage } from '../../pages/LoginPage';
import { DashboardPage } from '../../pages/DashboardPage';

type MyFixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
  authenticatedPage: void;
};

export const test = base.extend<MyFixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },

  dashboardPage: async ({ page }, use) => {
    await use(new DashboardPage(page));
  },

  authenticatedPage: async ({ page }, use) => {
    await page.goto('/login');
    await page.getByLabel('Email').fill(process.env.TEST_USER_EMAIL!);
    await page.getByLabel('Password').fill(process.env.TEST_USER_PASSWORD!);
    await page.getByRole('button', { name: 'Sign in' }).click();
    await page.waitForURL('/dashboard');
    await use();
  },
});

export { expect } from '@playwright/test';
```

Import in tests:

```typescript
import { test, expect } from '../fixtures';
```

---

## Step 4 — Writing Test Cases

UI Test — `tests/e2e/login.spec.ts`:

```typescript
import { test, expect } from '../fixtures';

test.describe('Login', () => {
  test('successful login redirects to dashboard', async ({ loginPage, page }) => {
    await loginPage.goto();
    await loginPage.login('user@example.com', 'password123');
    await expect(page).toHaveURL('/dashboard');
  });

  test('invalid credentials shows error', async ({ loginPage }) => {
    await loginPage.goto();
    await loginPage.login('bad@email.com', 'wrongpass');
    await expect(loginPage.errorMessage).toBeVisible();
    await expect(loginPage.errorMessage).toContainText('Invalid credentials');
  });
});
```

Test naming conventions:
- `[action] [context/condition]` — e.g., "submits form with valid data"
- Group related tests with `test.describe`
- Use `test.beforeEach` for repeated navigation

---

## Step 5 — API Tests

`tests/api/users.spec.ts`:

```typescript
import { test, expect } from '@playwright/test';

const BASE_URL = process.env.API_BASE_URL || 'https://api.your-app.com';

test.describe('Users API', () => {
  test('GET /users returns 200 with user list', async ({ request }) => {
    const response = await request.get(`${BASE_URL}/users`, {
      headers: { Authorization: `Bearer ${process.env.API_TOKEN}` },
    });

    expect(response.status()).toBe(200);
    const body = await response.json();
    expect(Array.isArray(body.data)).toBeTruthy();
  });

  test('POST /users creates a new user', async ({ request }) => {
    const response = await request.post(`${BASE_URL}/users`, {
      headers: { Authorization: `Bearer ${process.env.API_TOKEN}` },
      data: { name: 'Test User', email: `test+${Date.now()}@example.com` },
    });

    expect(response.status()).toBe(201);
    const user = await response.json();
    expect(user).toHaveProperty('id');
  });
});
```

---

## Step 6 — CI Pipeline with HTML Report

`.github/workflows/playwright.yml`:

```yaml
name: Playwright Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Run tests
        run: npx playwright test
        env:
          BASE_URL: ${{ secrets.BASE_URL }}
          TEST_USER_EMAIL: ${{ secrets.TEST_USER_EMAIL }}
          TEST_USER_PASSWORD: ${{ secrets.TEST_USER_PASSWORD }}
          API_TOKEN: ${{ secrets.API_TOKEN }}

      - name: Upload HTML report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

---

## MCP + Claude Code CLI Integration

When using Claude Code CLI with the Playwright MCP server, add to `.claude/mcp_config.json`:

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

Start Claude Code in your project:

```bash
claude
```

Useful prompts to give Claude Code:
- "Write a POM for the checkout page and a test for the happy path"
- "Add a fixture for authenticated state"
- "Run the tests and fix any failures"
- "Generate API tests for the /orders endpoint"
- "Add the CI workflow for GitHub Actions"

---

## Checklist Before Committing Tests

- [ ] Selectors use `getByRole`, `getByLabel`, or `getByTestId`
- [ ] No hardcoded waits (`waitForTimeout`) — use `waitForURL`, `waitForSelector`, or auto-wait
- [ ] Secrets are in environment variables, not hardcoded
- [ ] Each test is independent (no shared state between tests)
- [ ] POM methods contain no assertions
- [ ] CI workflow uploads the HTML report as an artifact

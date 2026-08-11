# Advanced Playwright Test Automation Suite

A comprehensive test automation framework built with [Playwright](https://playwright.dev/) and TypeScript. This repository demonstrates advanced end-to-end testing strategies, including stored state authentication, dynamic Page Object Models, custom fixtures, API request context integration, and visual regression testing.

---

## Key Features

- **Optimized Authentication**: UI & API authentication, session storage reuse, and multi-role (Admin/User) state setup.
- **Dynamic Page Objects & Fixtures**: Page Object Models with dynamic URL builders and custom reusable Playwright fixtures.
- **API Interception & Direct Calls**: Combined UI and API test execution using `APIRequestContext` for fast test execution and setup.
- **Data-Driven Testing**: Flexible test data management via environment variables (`.env`), JSON data files, and mock APIs.
- **Visual Regression Testing**: Automated visual checks and snapshot comparisons.
- **CI/CD Integration**: GitHub Actions workflow configuration with artifact storage and Slack integration capabilities.

---

## Tech Stack & Prerequisites

- **Playwright**: `^1.35.1`
- **Node.js**: `v20.x` or higher
- **npm**: `v9.x` or higher
- **TypeScript**

---

## Setup & Installation

1. **Clone the repository**:
   ```bash
   git clone <YOUR_REPOSITORY_URL>
   cd tau-advanced-playwright
   ```

2. **Configure Environment Variables**:
   Copy the example environment file and fill in your credentials:
   ```bash
   cp .env.example .env
   ```

3. **Install Dependencies**:
   ```bash
   npm install
   ```

4. **Install Playwright Browsers**:
   ```bash
   npx playwright install --with-deps
   ```

---

## Running Tests

Refer to `package.json` for all available test scripts:

- **Run all UI tests (Chromium)**:
  ```bash
  npm run test-ui-c
  ```
- **Run Admin role authenticated tests**:
  ```bash
  npm run test-ui-auth-admin
  ```
- **Run User role authenticated tests**:
  ```bash
  npm run test-ui-auth-user
  ```
- **Run Multi-role authentication suite**:
  ```bash
  npm run test-ui-auth
  ```
- **Run Visual Regression tests**:
  ```bash
  npm run test-vrt
  ```
- **Run tests in headed mode**:
  ```bash
  npm run test-ui-h
  ```

---

## Project Architecture

```
├── .github/              # CI/CD Workflows & Configuration
├── exercises/            # Test automation exercises & practice scenarios
├── extra-resources/      # Supplementary Playwright & testing documentation
├── tests/
│   ├── api/              # API request handlers and collections
│   ├── data/             # Mock test data (JSON & TS objects)
│   ├── setup/            # Global setup & authentication state handlers
│   ├── ui/
│   │   ├── fixtures/     # Custom Playwright test fixtures
│   │   ├── pages/        # Page Object Model (POM) classes
│   │   ├── specs/        # Core end-to-end spec files
│   │   └── specs-auth/   # Multi-role authentication specs
│   └── utils/            # Helper utilities, hooks, & URL builders
├── playwright.config.ts  # Master Playwright configuration
└── package.json
```

---

## License

This project is open-source and available under the [MIT License](LICENSE).


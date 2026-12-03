# CIS*4150 Accessibility Testing — WCAG 2.2 Level A Testbench

GitHub: https://github.com/Jazzsw/CIS4150-Accessibility-Testing

An applied research testbench for **CIS*4150 (Software Reliability and Testing)** evaluating the effectiveness and limitations of automated web accessibility testing

## Prerequisites & Reproducibility

To ensure reproducible builds and verifiable test results, use the following environment:

- **Node.js**: `^22.18.0` or `>=24.12.0` (as declared in `package.json`; includes `npm`, which Playwright uses internally to start the local web server).
- **pnpm**: Package manager used with the committed `pnpm-lock.yaml` lockfile.

### Pinned Tool & Dependency Versions (`pnpm-lock.yaml`)

| Package / Tool | Pinned Version | Role |
| --- | --- | --- |
| `vue` | `3.5.45` | Frontend UI framework |
| `vite` | `8.3.6` | Development server and production bundler |
| `typescript` | `6.0.3` | Static type checking |
| `@playwright/test` | `1.65.0` | Cross-browser E2E test runner |
| `@axe-core/playwright` / `axe-core` | `4.14.0` | Automated WCAG accessibility analysis engine |

---

## Setup & Installation

1. **Install dependencies** using the frozen lockfile so exact dependency versions are reproduced:

   ```sh
   pnpm install --frozen-lockfile
   ```

2. **Install Playwright browser binaries** (Chromium, Firefox, and WebKit) before running tests for the first time:

   ```sh
   pnpm exec playwright install
   ```

   > **Linux note:** If running on Linux without system browser libraries installed, run `pnpm exec playwright install --with-deps` instead.

---

## Running the Application

### Development Server (Hot Reload)

Start the local Vite development server (defaults to `http://localhost:5173`):

```sh
pnpm dev
```

## Running the Automated Tests

Playwright is configured in `playwright.config.ts` to automatically start (or reuse) the web server before executing `e2e/accessibility.spec.ts` across three browser engines: **Chromium**, **Firefox**, and **WebKit**.

### Run the Full Cross-Browser Suite (Local Mode)

```sh
pnpm test:e2e
```

### Viewing the HTML Test Report

Playwright writes an HTML report to `playwright-report/` after each test run (and captures execution traces on first retry). Open the report in your browser with:

```sh
pnpm exec playwright show-report
```

# Optii OrangeHRM Project Structure

## Project Root
```
optii-orangehrm/
```

### Root Files

| File | Description |
|------|-------------|
| **package.json** | NPM package configuration file containing dependencies, scripts, and project metadata |
| **playwright.config.ts** | Playwright test framework configuration and browser settings |
| **README.md** | Project documentation and setup instructions |

---

## Folders

### 📁 fixtures/
**Purpose:** Reusable test data and setup fixtures

Contains fixture files that provide test data, mock objects, and setup/teardown logic for different test features:
- `homePage.fixture.ts` - Fixtures for home page tests
- `login.fixture.ts` - Fixtures for login tests and user credentials
- `recruitment.fixture.ts` - Fixtures for recruitment feature tests

---

### 📁 gherkin/
**Purpose:** BDD Feature specifications using Gherkin syntax

Contains human-readable Gherkin/Cucumber feature files that describe test scenarios:
- `homePage-feature.md` - Home page functionality specifications
- `login-feature.md` - Login feature specifications
- `recruitment-feature.md` - Recruitment feature specifications
- `sideBar-feature.md` - Sidebar navigation specifications

---

### 📁 locators/
**Purpose:** Web element selectors centralized by page

Contains selector definitions for page elements, following the Page Object Model pattern:
- `dashboard.locators.ts` - Selectors for dashboard page elements
- `login.locators.ts` - Selectors for login page elements
- `recruitment.locators.ts` - Selectors for recruitment page elements

---

### 📁 pages/
**Purpose:** Page Object Models for each application page/feature

Contains abstracted page interactions and methods following the Page Object Model design pattern:
- `dashboard.page.ts` - Dashboard page interactions and methods
- `login.page.ts` - Login page interactions and authentication flows
- `recruitment.page.ts` - Recruitment page interactions and candidate management

---

### 📁 tests/
**Purpose:** Automated test specifications

Contains Playwright test files that execute the actual test cases:
- `homePage.spec.ts` - Home page tests
- `login.spec.ts` - Login authentication tests
- `recruitment.spec.ts` - Recruitment feature tests

---

### 📁 playwright-report/
**Purpose:** Generated test execution reports

Contains HTML test reports and supporting assets generated after test runs:
- `index.html` - Main test report dashboard
- `data/` - Report metadata and coverage data
- `trace/` - Browser trace recordings and performance data
  - Various CSS, JS, and HTML files for interactive report visualization

---

### 📁 test-results/
**Purpose:** Individual test failure details and artifacts

Contains directories for each failed test with error screenshots and context:
- Test result folders organized by test name and browser type
- `error-context.md` - Failure details with stack traces and logs

---

### 📁 utilities/
**Purpose:** Shared helper functions and utility modules

Contains reusable utility functions, helpers, and common functionality used across tests

---

## Architecture Overview

This project follows the **Page Object Model (POM)** design pattern:

```
Test Files (tests/) 
    ↓
    Uses Pages (pages/)
    ↓
    Uses Locators (locators/)
    ↓
    Uses Fixtures (fixtures/)
```

**BDD Driven:** Feature specifications in `gherkin/` guide test development described in `tests/`

**Data Driven:** Fixtures provide reusable test data and setup/teardown logic

**Maintainable:** Centralized locators and page interactions make tests resilient to UI changes

---

## File Organization Summary

| Category | Folder | Purpose |
|----------|--------|---------|
| **Configuration** | Root | Project & Playwright setup |
| **Test Data** | `fixtures/` | Test data & setup |
| **Specifications** | `gherkin/` | BDD feature files |
| **Selectors** | `locators/` | Element selectors |
| **Page Logic** | `pages/` | Page Object Models |
| **Test Cases** | `tests/` | Executable tests |
| **Reports** | `playwright-report/` | Test execution reports |
| **Results** | `test-results/` | Failure details |
| **Reusable Code** | `utilities/` | Helper functions |

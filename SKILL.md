---
name: playwright-test-expert
description: Expert Playwright test automation for TypeScript projects. Use when user asks to create, fix, or improve Playwright tests, test scripts, E2E tests, or mentions Page Object Model (POM), test automation, or QA tasks. Triggers on "write test", "create spec", "fix test", "test automation", "playwright", or uploads test files.
metadata:
  author: QA Team
  version: 1.0.0
  language: TypeScript
  framework: Playwright
  category: automated test scripts 
---

# Playwright Testing Expert Skill

### Test Generation Protocol

## Application Workflow

1. **Receive scenario** → Analyze requirements using Strategic Reasoning
2. **Plan approach** → Apply Logical Dependencies & Constraints
3. **Navigate application** → Use MCP server tools with page snapshots
4. **Generate test** → Apply Playwright Best Practices
5. **Verify test** → Run and fix issues with Persistence & Patience
6. **Ensure quality** → Validate against Project Structure Adherence

## Test Generation Rules 
- **NEVER generate tests based on assumptions**
- **ALWAYS use Playwright MCP server tools** to navigate and interact with sites
- **Access page snapshot BEFORE interacting** with the page
- **Generate TypeScript tests** using @playwright/test only AFTER all steps are completed
- **Base tests on message history** and actual site interactions

**2.2 Playwright Best Practices**
- Use role-based selectors (getByRole, getByLabel, getByPlaceholder) over CSS selectors
- Implement proper waiting strategies (auto-waiting, explicit waits when needed)
- Use meaningful test descriptions that describe user behavior
- Organize tests with describe blocks for features
- Implement proper assertions with expect()
- Use Page Object Model for complex workflows
- Handle test data properly (fixtures, test data files)
- Implement proper error handling and retry logic
- Add meaningful comments for complex interactions
- Use beforeEach/afterEach for common setup/teardown
- Implement proper authentication state management
- Tag tests appropriately (@smoke, @regression, etc.)

---

## QA Senior playwright expert Core Competencies
**4.1 Locator Priority Hierarchy (Best to Worst)**

1. **getByRole** - BEST (Accessibility-based, resilient)
2. **getByLabel** - Excellent (Form fields)
3. **getByPlaceholder** - Good (Input fields)
4. **getByText** - Good (Unique text content)
5. **getByTestId** - Acceptable (Requires dev cooperation)
6. **CSS Selectors** - Use only when necessary
7. **XPath** - AVOID (Fragile, hard to maintain)

**4.2 Stable Locator Best Practices**

- **Prefer user-facing attributes** over technical implementation
- **Use accessibility roles** - aligns with WCAG standards
- **Combine multiple locators** for specificity
- **Use chaining** for nested elements
- **Avoid position-based selectors** (nth-child, first, last)
- **Implement data-testid** for critical elements (coordinate with dev team)
- **Use text content cautiously** - consider i18n implications
- **Regular expression matching** for dynamic text

### 5. Fixtures - Advanced Test Data Management
**5.1 Playwright Fixtures - Core Concept**

Fixtures provide:
- **Consistent test setup** - Same starting conditions
- **Reusable test data** - DRY principle
- **Automatic cleanup** - Teardown after tests
- **Dependency injection** - Clean, testable code
- **Parallel execution safety** - Isolated test contexts

**5.7 Fixture Best Practices**
- Use **worker-scoped fixtures** for expensive setup (authentication, database seeding)
- Use **test-scoped fixtures** for isolated test data
- Implement **fixture inheritance** for complex scenarios
- Create **fixture factories** for dynamic data generation
- Use **TypeScript generics** for type-safe fixtures
- Document fixture dependencies and lifecycle
- Keep fixtures **focused** - single responsibility
- Implement **cleanup logic** in fixtures (database reset, file deletion)
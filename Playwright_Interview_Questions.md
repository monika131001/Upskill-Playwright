# Playwright Automation – Interview Questions

---

## 1. Basics & Core Concepts

### Q1. What is Playwright and why did you choose it over Selenium?
Playwright is a browser automation tool built by Microsoft. It supports Chromium, Firefox, and WebKit with a single API.

**Why I prefer it:**
- Auto-waiting – no need to add explicit waits for most actions, Playwright waits for the element to be actionable.
- Faster execution – runs on WebSocket-based communication instead of Selenium's HTTP-based WebDriver protocol.
- Built-in support for multiple tabs, iframes, and shadow DOM.
- Auto-generates test code with Codegen.
- Built-in test runner, reporters, and parallel execution — no need for separate frameworks like TestNG.

### Q2. What languages does Playwright support?
JavaScript/TypeScript, Python, Java, and .NET (C#).

### Q3. What is auto-waiting in Playwright?
Before performing an action (click, fill, etc.), Playwright automatically checks the element is:
- Attached to DOM
- Visible
- Stable (not animating)
- Enabled
- Editable (for input actions)
- Receives events (not blocked by another element)

Only after all these checks pass does it perform the action. This is why we don't need `Thread.sleep()` or manual waits like in Selenium.

### Q4. What is the difference between Page, Browser, BrowserContext?
- **Browser** – the actual browser instance (Chromium/Firefox/WebKit).
- **BrowserContext** – an isolated, incognito-like session inside a browser. Each context has its own cookies, storage, cache. You can create multiple contexts from one browser.
- **Page** – a single tab inside a browser context. One context can have multiple pages.

Example: One browser → multiple contexts (different users) → each context has multiple pages (tabs).

---

## 2. Locators

### Q5. What are locators in Playwright?
Locators are the way we find elements on a page. They are lazy — meaning they don't locate the element immediately when created, only when an action is performed. This makes them auto-retrying.

### Q6. What locator strategies have you used?
```javascript
page.locator('css=selector')
page.getByRole('button', { name: 'Submit' })
page.getByText('Welcome')
page.getByLabel('Username')
page.getByPlaceholder('Enter email')
page.getByTestId('submit-btn')
page.getByTitle('Close')
```
I prefer `getByRole` and `getByTestId` because they are less likely to break with UI changes compared to CSS/XPath.

### Q7. Difference between `locator()` and `page.$()` or `page.$$()`?
- `page.$()` / `page.$$()` return element handles immediately (a snapshot at that point in time) — considered legacy now.
- `locator()` is lazy and auto-retrying — recommended approach for all modern Playwright scripts.

### Q8. How do you handle dynamic elements/locators?
- Use relative locators with partial text or attribute matching: `page.locator("//button[contains(text(),'Submit')]")`
- Use `getByRole` with accessible name instead of relying on changing CSS classes.
- Use `data-testid` attributes if the dev team can add them — most stable approach.

---

## 3. Waits & Synchronization

### Q9. Do we need explicit waits in Playwright?
Rarely. Auto-waiting handles most cases. But for specific scenarios we use:
```javascript
await page.waitForSelector('.loader', { state: 'hidden' });
await page.waitForURL('**/dashboard');
await page.waitForLoadState('networkidle');
await page.waitForResponse(response => response.url().includes('/api/data'));
```

### Q10. How do you handle a page that loads data via an API call after page load?
```javascript
await Promise.all([
  page.waitForResponse(resp => resp.url().includes('/api/orders') && resp.status() === 200),
  page.click('#loadOrders')
]);
```
This ensures we wait for both the click action and the API response together — avoids race conditions.

---

## 4. Actions & Assertions

### Q11. How do you handle dropdowns, checkboxes, and radio buttons?
```javascript
// Dropdown
await page.selectOption('#country', 'India');

// Checkbox
await page.check('#terms');
await page.uncheck('#terms');

// Radio button
await page.check('input[value="male"]');
```

### Q12. How do you handle alerts/popups in Playwright?
```javascript
page.on('dialog', async dialog => {
  console.log(dialog.message());
  await dialog.accept(); // or dialog.dismiss()
});
```
We register the listener **before** triggering the action that causes the dialog.

### Q13. How do you handle multiple tabs/windows?
```javascript
const [newPage] = await Promise.all([
  context.waitForEvent('page'),
  page.click('#openNewTab')
]);
await newPage.waitForLoadState();
```

### Q14. How do you handle iframes?
```javascript
const frame = page.frameLocator('#myFrame');
await frame.locator('#username').fill('test');
```

### Q15. What assertions have you used?
```javascript
await expect(page.locator('.title')).toHaveText('Dashboard');
await expect(page).toHaveURL(/dashboard/);
await expect(page.locator('#btn')).toBeEnabled();
await expect(page.locator('#msg')).toBeVisible();
await expect(locator).toHaveCount(5);
```
These are auto-retrying assertions — Playwright retries until it passes or times out (default 5 seconds).

---

## 5. Test Structure & Framework

### Q16. What is the structure of a Playwright test file?
```javascript
import { test, expect } from '@playwright/test';

test.describe('Login Feature', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('https://example.com/login');
  });

  test('should login with valid credentials', async ({ page }) => {
    await page.fill('#username', 'admin');
    await page.fill('#password', 'admin123');
    await page.click('#loginBtn');
    await expect(page).toHaveURL(/dashboard/);
  });
});
```

### Q17. What are fixtures in Playwright?
Fixtures are reusable pieces of setup/teardown logic injected into tests (like `page`, `context`, `browser`). We can also create **custom fixtures**, e.g., a fixture that logs in a user before every test so we don't repeat login code.

```javascript
import { test as base } from '@playwright/test';

export const test = base.extend({
  loggedInPage: async ({ page }, use) => {
    await page.goto('/login');
    await page.fill('#username', 'admin');
    await page.fill('#password', 'admin123');
    await page.click('#loginBtn');
    await use(page);
  },
});
```

### Q18. How do you run tests in parallel?
By default, Playwright runs test **files** in parallel using multiple workers.
```javascript
// playwright.config.ts
export default {
  workers: 4,
  fullyParallel: true,
};
```
We can also control parallelism per file using `test.describe.configure({ mode: 'parallel' })`.

### Q19. How do you run tests on multiple browsers?
Configured in `playwright.config.ts` under `projects`:
```javascript
projects: [
  { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
  { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
  { name: 'webkit', use: { ...devices['Desktop Safari'] } },
]
```
Running `npx playwright test` runs on all configured browsers.

### Q20. What is Page Object Model (POM) and how do you implement it in Playwright?
POM separates page locators/actions from test logic — improves reusability and maintenance.
```javascript
// LoginPage.js
class LoginPage {
  constructor(page) {
    this.page = page;
    this.username = page.locator('#username');
    this.password = page.locator('#password');
    this.loginBtn = page.locator('#loginBtn');
  }
  async login(user, pass) {
    await this.username.fill(user);
    await this.password.fill(pass);
    await this.loginBtn.click();
  }
}
module.exports = { LoginPage };
```

---

## 6. API Testing & Network

### Q21. Can Playwright do API testing?
Yes. Playwright has a built-in `request` context for making API calls — no separate library like RestAssured needed.
```javascript
const response = await request.get('https://api.example.com/users/1');
expect(response.status()).toBe(200);
const body = await response.json();
```

### Q22. How do you mock/intercept network requests?
```javascript
await page.route('**/api/orders', route => {
  route.fulfill({
    status: 200,
    body: JSON.stringify({ orders: [] }),
  });
});
```
Useful for testing empty states, error states, or slow network conditions without depending on backend.

### Q23. How do you combine UI login with API for setup (to speed up tests)?
Instead of logging in through UI every test (slow), we call the login API directly and inject the auth token/cookie into browser context:
```javascript
const response = await request.post('/api/login', { data: { user, pass } });
const { token } = await response.json();
await context.addCookies([{ name: 'authToken', value: token, url: baseURL }]);
```

---

## 7. Debugging & Reporting

### Q24. How do you debug a failing Playwright test?
- `npx playwright test --debug` – opens Playwright Inspector.
- `page.pause()` – pauses execution at that line.
- Trace Viewer – records DOM snapshots, network, console logs.
- `--headed` mode to visually see the browser.

### Q25. What is Trace Viewer?
A tool to record and replay test execution — shows screenshots at every step, network calls, console logs. Very useful for debugging CI failures since we can't see the browser directly there.
```javascript
// playwright.config.ts
use: {
  trace: 'on-first-retry',
}
```

### Q26. How do you take screenshots and videos?
```javascript
await page.screenshot({ path: 'screenshot.png' });
```
```javascript
// playwright.config.ts
use: {
  screenshot: 'only-on-failure',
  video: 'retain-on-failure',
}
```

### Q27. What reporters have you used?
- HTML reporter (`npx playwright show-report`)
- Allure reporter (for detailed dashboards, integrated with CI)
- JUnit/List reporter for CI logs

---

## 8. CI/CD & Real Project Scenarios

### Q28. How do you integrate Playwright with CI/CD (Jenkins/GitHub Actions)?
- Install dependencies and browsers: `npx playwright install --with-deps`
- Run tests: `npx playwright test`
- Publish HTML/Allure report as a build artifact
- Configure retries for flaky tests in CI: `retries: 2` in config

### Q29. How do you handle flaky tests?
- Use proper auto-waiting locators instead of hard waits.
- Avoid depending on fixed timing; wait for actual conditions (API response, element state).
- Use `test.retry()` in config as a safety net, but the real fix is identifying the root cause using Trace Viewer.
- Isolate tests properly using fresh `BrowserContext` per test to avoid shared state issues.

### Q30. How do you manage test data (avoid hardcoding)?
- Use environment variables / `.env` files for URLs, credentials.
- Use API calls to create test data before the test and clean up after (in `beforeEach`/`afterEach`).
- Use JSON/CSV files or faker libraries for generating dynamic data.

### Q31. How do you handle file upload/download?
```javascript
// Upload
await page.setInputFiles('#fileInput', 'path/to/file.pdf');

// Download
const [download] = await Promise.all([
  page.waitForEvent('download'),
  page.click('#downloadBtn'),
]);
await download.saveAs('path/to/save/file.pdf');
```

### Q32. What challenges did you face in your project using Playwright?
*(Answer this with your own real example — interviewers love this one. Example structure:)*
- **Challenge:** Shadow DOM elements in a web component library weren't accessible with normal locators.
- **Solution:** Used `page.locator('css=custom-element >>> #innerButton')` to pierce shadow DOM, or used `getByRole` since Playwright auto-pierces shadow DOM in most cases.

---

## 9. Playwright vs Selenium (Common Comparison Question)

| Feature | Playwright | Selenium |
|---|---|---|
| Auto-wait | Yes, built-in | No, needs explicit waits |
| Speed | Faster (WebSocket) | Slower (HTTP) |
| Multi-tab/frame handling | Native support | Complex to manage |
| Test runner | Built-in | Needs TestNG/JUnit |
| API testing | Built-in | Needs RestAssured |
| Browser support | Chromium, Firefox, WebKit | All major browsers + IE |
| Parallel execution | Built-in, easy config | Needs Grid setup |

---

## 10. Quick Rapid-Fire Round

- **Q: Default timeout in Playwright?** → 30 seconds for actions, 5 seconds for assertions (configurable).
- **Q: How to run a single test file?** → `npx playwright test tests/login.spec.ts`
- **Q: How to run tests in headed mode?** → `npx playwright test --headed`
- **Q: How to generate code automatically?** → `npx playwright codegen <url>`
- **Q: Can Playwright test mobile views?** → Yes, using `devices['iPhone 13']` in config.
- **Q: How to handle shadow DOM?** → Playwright pierces open shadow DOM automatically with most locators.
- **Q: What's `context.storageState()` used for?** → Saving login session (cookies + local storage) to reuse across tests, avoiding repeated logins.

---

## Tips for the Interview
1. Always relate answers to a real project example — interviewers value practical experience over textbook definitions.
2. If asked "why Playwright over Selenium," don't just list features — mention how it improved test stability/speed in your actual project.
3. Be ready to explain **one flaky test you fixed** and **one framework decision you made** (like POM structure or fixture design) — these come up often at 3 YOE level.
4. Keep answers short first, then expand only if the interviewer asks "can you explain more?"

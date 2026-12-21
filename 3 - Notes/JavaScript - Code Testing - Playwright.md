Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
Playwright is used to test a web app end-to-end. It launches an actual browser (Chromium, Firefox or WebKit) and interacts with our web application.
# How it works
The typical process is:
1. Playwright starts a browser.    
2. It opens a page with your application (usually running on a local development or test server).    
3. The browser downloads and executes your application's JavaScript.    
4. The browser creates the DOM and renders the application.    
5. Playwright interacts with the application: clicks buttons, enters text, navigates between pages, etc.    
6. Playwright checks whether the application behaves as expected.
## Where the code runs
Playwright test code usually runs in a separate Node.js process, not inside the browser's JavaScript execution environment. 

But it can also run the code inside the browser using `page.evaluate`.
# How do we interact with the application?
Playwright provides methods for finding elements and simulating user interactions.

For example:
```JavaScript
import { test, expect } from '@playwright/test';

test('should add a task', async ({ page }) => {

    await page.goto('http://localhost:3000');

    await page.getByPlaceholder('Enter a task...')
        .fill('Buy groceries');

    await page.getByText('Add task').click();

});
```

Here:
- `page.goto()` opens your application.    
- `getByPlaceholder()` finds an input.    
- `fill()` enters text into the input.    
- `getByText()` finds an element containing specific text.    
- `click()` simulates clicking it.    

Notice that we don't need React Testing Library's `render()`. The application is already running, and the browser renders it normally.
# How do we check results?
Playwright provides an `expect()` function for assertions.

For example:
```JavaScript
await expect(
    page.getByText('Buy groceries')
).toBeVisible();
```

This checks whether the task is visible on the page.

Other examples:
```JavaScript
// Check whether an element exists and is visible
await expect(page.getByText('Buy groceries')).toBeVisible();

// Check whether an input is empty
await expect(
    page.getByPlaceholder('Enter a task...')
).toHaveValue('');

// Check whether an element is not visible
await expect(
    page.getByText('Error creating task')
).not.toBeVisible();

// Check the URL
await expect(page).toHaveURL('http://localhost:3000/tasks');

// Check the number of matching elements
await expect(page.getByRole('listitem')).toHaveCount(3);
```

**An important feature:** Playwright assertions automatically retry until the condition is satisfied or a timeout is reached.

This means you usually don't need to use a separate `waitFor()` like in Testing Library.
# Run JavaScript in a browser - `page.evaluate()`
Playwright also allows to execute JavaScript inside the browser using `page.evaluate()`.

For example:
```JavaScript
const title = await page.evaluate(() => {
    return document.title;
});

expect(title).toBe('My Todo App');
```

Here:
- The callback passed to `page.evaluate()` executes inside the browser.    
- It accesses the browser's `document`.    
- It returns the page title to the Playwright test.    
- The test checks the returned value.    

You can also access application variables and execute functions if they are exposed to the page's accessible JavaScript context.

However, this is generally not the preferred way to test application behavior. It's usually better to interact with the application through its UI and verify observable results.
# Check results of tests
When we run:
```shell
npx playwright test
```

Playwright executes tests and reports their results in the terminal.

For example:
```
Running 3 tests using 1 worker

✓ should add a task
✓ should remove a task
✗ should display an error when task creation fails

2 passed
1 failed
```

For failed tests, it provides information about which assertion failed and why.

We can also generate an HTML report:
```bash
npx playwright show-report
```

This opens a browser-based report where you can inspect:
- Passed and failed tests.    
- Error messages and failed assertions.    
- Screenshots (if configured).    
- Execution traces, including browser interactions.    
- Videos (if configured).
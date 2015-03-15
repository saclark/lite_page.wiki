## Assumptions made by LitePage
LitePage makes three basic assumptions:

- You are using `Watir Webdriver`
- You are storing the browser instance in a variable named `@browser` (provided for classes that include `LitePage`)
- All "page object" classes have an `initialize` method which expects a browser instance as its first argument (provided for classes that include `LitePage`).
# SauceDemo Playwright Automation

**Name:** Hassan Nasir
**Student ID:** SE-231068

## How to run the tests
Run `npm install` followed by `npx playwright install` to set up dependencies, then run `npx playwright test` to execute all tests (use `npx playwright test --headed` to watch them run in a browser, or `npx playwright show-report` to view the HTML report after a run).

## Project Structure
- `pages/` — Page Object Model classes (`LoginPage`, `InventoryPage`, `CheckoutPage`)
- `tests/` — Test specs
  - `login.spec.js` — Positive & negative login tests using `LoginPage` (Part B)
  - `cart-checkout-sort.spec.js` — Add to cart, checkout, logout, sort tests (Part A)

## Application Under Test
- URL: https://www.saucedemo.com
- Credentials: `standard_user` / `secret_sauce`

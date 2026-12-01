# Playwright Test Framework

A practice project for building a Playwright test framework in JavaScript: UI end-to-end tests built on the Page Object Model, plus API tests.

## Stack

- [Playwright Test](https://playwright.dev/) (`@playwright/test`)
- JavaScript (ES modules)
- Page Object Model
- [`@faker-js/faker`](https://fakerjs.dev/) for generated test data
- `dotenv` for environment configuration (base URLs, payment test data)

## Project structure

```
tests/
  e2e.spec.js        UI end-to-end order flow
  API.spec.js        API tests (GET, POST, PATCH)
page-object/         Page classes: Register, Login, Catalog, Card, Checkout, MyAccount
data/testData.js     Test data (generated users, card data, API payloads)
playwright.config.js Projects: e2e-tests, api-tests
```

## What is covered

**E2E (`e2e.spec.js`)** — one order flow, split into `test.step` blocks:
registration, login, adding 2 products to the cart, verifying cart contents and total price, paying at checkout, verifying the order and the total in the account page, logout.
It also uses `beforeAll` / `beforeEach` / `afterEach` / `afterAll` hooks; a screenshot is saved when a test fails.

**API (`API.spec.js`)** — `GET /posts/1`, `POST /posts`, `PATCH /posts/1` with status code and response body checks.

## Getting started

```bash
npm install
npx playwright install
```

Create a `.env` file in the project root:

```
UI_BASE_URL=<base URL of the web app under test>
API_BASE_URL=<base URL of the API under test>
CARD_NUMBER=<test card number>
CARD_DATE=<test card expiry date>
```

## Running tests

```bash
npm run ui-e2e   # UI end-to-end tests (project: e2e-tests)
npm run api      # API tests (project: api-tests)
```

Open the HTML report of the last run:

```bash
npx playwright show-report
```

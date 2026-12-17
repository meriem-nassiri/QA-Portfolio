# Test Plan – SauceDemo (E-Commerce Web App)

## 1. Objective
Validate the core user journeys, functional accuracy, negative/edge-case handling, and UI stability of the SauceDemo web application (`https://www.saucedemo.com/`).

## 2. Scope
**In Scope**
- User authentication (valid login, invalid credentials, locked-out user, empty fields)
- Product inventory display and sorting (name A–Z/Z–A, price low–high/high–low)
- Shopping cart operations (add item, remove item, cart badge count updates)
- End-to-end checkout workflow (form validation, order summary, confirmation)
- Session management (logout and browser back-button behavior)

**Out of Scope**
- Backend payment gateway integration
- Load, stress, and performance testing
- Security/penetration testing

## 3. Test Environment
- **Application URL:** `https://www.saucedemo.com/`
- **OS:** Windows 11
- **Browser:** Google Chrome (Latest)
- **Tools:** Google Sheets (Test Cases & Bug Log), Playwright/Python (UI Automation)

## 4. Test Strategy
- **Manual Functional & Regression Testing:** Execute positive, negative, and boundary test scenarios documented in Google Sheets.
- **Defect Management:** Log reproducible bugs with severity, priority, environment, exact reproduction steps, and screenshots.
- **Automated Smoke Checks:** Automate critical login and cart flows using Playwright with Python.

## 5. Entry & Exit Criteria
- **Entry Criteria:** Application URL is accessible; test accounts (`standard_user`, `locked_out_user`, `problem_user`) are available.
- **Exit Criteria:** 100% of planned test cases are executed, results are recorded in Google Sheets, and all discovered defects are documented with evidence.

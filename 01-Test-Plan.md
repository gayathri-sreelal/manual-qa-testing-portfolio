# Test Plan — Web Application Functional & Regression Release

## 1. Objective
Validate core end-to-end user workflows (authentication, catalog search, cart & checkout, order history, and role-based access) prior to production release, ensuring functional accuracy, UI consistency, and defect-free critical paths.

## 2. Scope
### In Scope
- User Registration, Login, Logout & Session Timeout
- Product Search, Filtering & Sorting
- Shopping Cart (Add, Update Quantity, Remove, Price Recalculation)
- Checkout & Order Confirmation Workflow
- Cross-browser UI compatibility (Chrome, Edge, Firefox) & Responsive Viewport checks

### Out of Scope
- Third-party payment gateway settlement internals (tested via sandbox mock responses)
- Penetration / DDoS security auditing

## 3. Test Types & Strategy
- **Smoke & Sanity:** Verify build stability on deployment before full execution.
- **Functional & Negative Testing:** Validate all positive flows, invalid inputs, and boundary conditions.
- **Integration & Data Validation:** Confirm UI totals match backend API payloads and SQL records.
- **Regression & UAT:** Re-run critical suite after bug fixes and validate acceptance criteria.

## 4. Entry & Exit Criteria
- **Entry Criteria:** Requirements frozen, QA environment deployed, smoke test passed, test data seeded.
- **Exit Criteria:** 100% critical/high test cases executed, 0 open Blocker/Critical defects, >= 95% pass rate on regression suite, test summary sign-off.

## 5. Test Environment & Tools
- **Browsers:** Chrome (Latest), Microsoft Edge (Latest), Firefox
- **Tools:** JIRA (Defect Tracking), Postman (API Verification), SQL (Backend Checks), Chrome DevTools

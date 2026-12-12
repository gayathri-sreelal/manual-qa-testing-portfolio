# Test Cases — E-Commerce & User Workflow Suite

| TC ID | Module | Test Scenario | Preconditions | Test Steps | Expected Result | Type | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC_01 | Auth | Valid user login | Registered active user exists | 1. Open login page 2. Enter valid email & password 3. Click Login | Redirected to dashboard; session cookie created | Smoke | High |
| TC_02 | Auth | Login with invalid password | Registered user exists | 1. Enter valid email 2. Enter wrong password 3. Click Login | Error message shown; login blocked; password field cleared | Negative | High |
| TC_03 | Auth | Login with empty fields | On login page | 1. Leave email & password blank 2. Click Login | Inline validation error for both required fields | Negative | Medium |
| TC_04 | Auth | Password masking toggle | On login page | 1. Type password 2. Click eye icon | Password toggles between masked and plain text | UI | Low |
| TC_05 | Auth | Session expiration on logout | User logged in | 1. Click Logout 2. Click browser Back button | User redirected to login; protected page not accessible | Security | High |
| TC_06 | Search | Search by exact product name | Catalog seeded | 1. Enter exact product title in search bar 2. Submit | Matching product displayed with correct price & thumbnail | Functional | High |
| TC_07 | Search | Search with non-existent keyword | Catalog seeded | 1. Enter `xyznonexistent999` 2. Submit | Friendly "No results found" message; no 500 error | Negative | Medium |
| TC_08 | Search | Special characters in search input | On home page | 1. Enter `<script>alert(1)</script>` 2. Submit | Input sanitized; no script execution or crash | Security | High |
| TC_09 | Filter | Filter products by price range | Category page open | 1. Set min=500, max=2000 2. Apply filter | Only items priced between 500 and 2000 shown | Functional | Medium |
| TC_10 | Cart | Add single item to cart | Product detail page open | 1. Click "Add to Cart" 2. Open Cart | Cart badge increments by 1; item & unit price match | Smoke | High |
| TC_11 | Cart | Update item quantity to 3 | 1 item in cart | 1. Change quantity from 1 to 3 2. Blur/Update | Subtotal updates to `3 x unit_price` accurately | Functional | High |
| TC_12 | Cart | Boundary check: quantity = 0 or negative | 1 item in cart | 1. Enter `0` or `-1` in quantity field | System prevents negative qty or prompts item removal | Boundary | Medium |
| TC_13 | Cart | Remove item from cart | 1 item in cart | 1. Click Remove icon 2. Confirm | Item removed; cart shows empty state; total = 0 | Functional | High |
| TC_14 | Cart | Cart persistence across page refresh | Item added while logged in | 1. Add item 2. Refresh browser (`F5`) | Cart retains added items and quantities | Regression | Medium |
| TC_15 | Checkout | Complete checkout with valid address | Cart has >= 1 item | 1. Click Checkout 2. Fill valid shipping details 3. Confirm order | Order ID generated; confirmation screen & email triggered | Smoke | High |
| TC_16 | Checkout | Checkout blocked with empty cart | Cart is empty | 1. Navigate directly to `/checkout` | Redirected to cart/catalog with empty-cart warning | Negative | High |
| TC_17 | Checkout | Invalid postal/PIN code validation | On shipping form | 1. Enter 3-digit PIN `123` 2. Click Continue | Validation error shown for invalid postal code format | Boundary | Medium |
| TC_18 | Checkout | Promo discount calculation | Valid coupon `SAVE10` active | 1. Apply `SAVE10` in checkout 2. Verify total | 10% discount deducted accurately before final total | Functional | Medium |
| TC_19 | Orders | Newly placed order appears in Order History | Order placed in TC_15 | 1. Open My Orders | Latest Order ID listed with status `Confirmed` and matching amount | Integration | High |
| TC_20 | Responsive | Mobile viewport layout (375x812) | Open DevTools mobile view | 1. Inspect Header, Cart & Checkout button | No horizontal overflow or overlapping text/buttons | UI | Medium |

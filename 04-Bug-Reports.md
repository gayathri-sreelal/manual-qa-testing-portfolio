# Sample Defect / Bug Reports

---

## BUG-01: Cart quantity accepts `0` and displays negative/zero subtotal instead of removing item
- **Linked Test Case:** TC_12
- **Severity:** Major
- **Priority:** High
- **Environment:** Chrome 131 / Windows 11 / Staging Build v2.4.1
- **Status:** Open (Assigned to Frontend Dev)

### Steps to Reproduce
1. Log in and add any item priced at ₹500 to the shopping cart.
2. Open the Cart page.
3. Manually type `0` into the quantity input box and press `Enter`.

### Expected Result
Quantity input should reject `0` (minimum 1) or prompt the user to remove the item from the cart.

### Actual Result
Cart saves quantity `0`, shows item row with subtotal `₹0.00`, and leaves the Checkout button enabled.

---

## BUG-02: Promo code discount does not recalculate when cart quantity is reduced on checkout
- **Linked Test Case:** TC_18
- **Severity:** Major
- **Priority:** Medium
- **Environment:** Edge 131 / Windows 11 / Staging Build v2.4.1
- **Status:** Fixed & Verified

### Steps to Reproduce
1. Add 2 items (₹1,000 each = ₹2,000) to cart.
2. Apply valid 10% coupon `SAVE10` (Discount = ₹200, Total = ₹1,800).
3. Navigate back to Cart, reduce quantity to 1 (₹1,000), and return to Checkout.

### Expected Result
Discount should recalculate to 10% of ₹1,000 (₹100), giving final total ₹900.

### Actual Result
Cached discount remained ₹200, resulting in an incorrect total of ₹800.

---

## BUG-03: "Proceed to Checkout" button clips outside viewport on 375px mobile screen
- **Linked Test Case:** TC_20
- **Severity:** Minor
- **Priority:** Medium
- **Environment:** Chrome DevTools iPhone SE (375x667)
- **Status:** Open

### Steps to Reproduce
1. Open the Cart page with at least 1 item on a `375px` width mobile viewport.
2. Scroll to the order summary footer.

### Expected Result
Checkout CTA button stays centered and fully clickable within the mobile viewport width.

### Actual Result
Right edge of the Checkout button overflows by ~24px due to fixed `min-width` on `.summary-card`.

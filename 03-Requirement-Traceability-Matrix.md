# Requirement Traceability Matrix (RTM)

| Req ID | Business / Functional Requirement | Linked Test Cases | Coverage Status | Latest Run Status |
| :--- | :--- | :--- | :--- | :--- |
| FR-01 | Users must be able to authenticate securely and terminate sessions cleanly. | TC_01, TC_02, TC_03, TC_04, TC_05 | Covered (100%) | Pass |
| FR-02 | Users must be able to search and filter products accurately without XSS/input failures. | TC_06, TC_07, TC_08, TC_09 | Covered (100%) | Pass |
| FR-03 | Shopping cart must accurately add, update, remove, and persist items across sessions. | TC_10, TC_11, TC_12, TC_13, TC_14 | Covered (100%) | 4 Pass / 1 Open Bug (BUG-01) |
| FR-04 | Checkout must validate address fields, apply discounts, and prevent empty-cart orders. | TC_15, TC_16, TC_17, TC_18 | Covered (100%) | 3 Pass / 1 Open Bug (BUG-02) |
| FR-05 | Completed orders must appear immediately in Order History with accurate totals. | TC_19 | Covered (100%) | Pass |
| NFR-01 | Key customer flows must render cleanly without overflow on mobile viewports. | TC_20 | Covered (100%) | 1 Open Bug (BUG-03) |

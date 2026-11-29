# QuickCart: risks, defects and assumptions

This is the full list of behaviours we tested against `PROJECT_SPECIFICATION.md`. The R-numbers are our own IDs for each spec rule, not a count of defects. **7 of them are confirmed defects** (R1, R2, R5, R6, R9, R10, R11); the others passed, are out of scope, or depend on an assumption where the spec is silent.

★ marks a risk that is not flagged by a `// seeded` comment in the code.

## Summary of the 7 defects

| ID | Defect in plain words |
| --- | --- |
| R1 | Bulk discount not given at exactly 10 units |
| R2 | Coupon rejected on its start and end dates (a single-day coupon can never be used) |
| R5 | Free shipping not given at exactly $100 |
| R6 | Tax not charged on shipping |
| R9 | Ordering exactly the available stock is rejected |
| R10 | Stock reserved before payment, and kept after a declined payment |
| R11 | The same product on two cart lines is not checked as one total |

All failing tests are tagged `@Tag("defect")`. Run them with `mvn test -Dgroups=defect`.

## Full risk table

| # | Behaviour | Spec rule | Code vs. spec | Why it's risky | Verdict | Tests |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | Bulk discount at quantity ≥ 10 | Pricing 2: 5% bulk discount when quantity is "10 or more" | `PricingService.java:24` uses `> 10` | Off-by-one at a money threshold, and quantity 10 is exactly the case people forget | **Defect** | `PricingServiceTest$BulkDiscount.bulkDiscountFromTenUnits` |
| R2 | Coupon valid on its start and end dates | Pricing 4: validity "includes both start and end dates" | `PricingService.java:52` excludes both ends. ★ A coupon whose start and end date are the same can never be used | Date edges are easy to get wrong in both directions | **Defect**; the single-day case is the same defect | `PricingServiceTest$CouponDates.couponValidityIncludesBothEnds`, `singleDayCouponIsValidOnItsDay` |
| R3 | Coupon needs ≥ $50 after discounts | Pricing 4: applied after bulk and GOLD if discounted merchandise is "at least $50.00" | `PricingService.java:35` | Depends on the order of discounts (bulk, then GOLD, then coupon) | No defect: coupon-minimum boundary tests pass | `PricingServiceTest$CouponMinimum` (passes) |
| R4 | Merchandise can't go below 0 | Pricing 5 | `PricingService.java:37` | Only triggers when the coupon is larger than the merchandise | No defect: never-negative tests and the **jqwik** property pass | `PricingServiceTest$NeverNegative`, `PricingPropertyTest` (pass) |
| R5 | Free shipping at ≥ $100 | Pricing 6: free when discounted merchandise is "$100.00 or more" | `PricingService.java:40` uses `> 100` | Off-by-one, and it compares unrounded values (★ e.g. 99.995) | **Defect** for `> 100`. The 99.995 case is spec-silent (assumption A1) | `PricingServiceTest$Shipping.freeShippingFromOneHundredDollars` |
| R6 | Tax on merchandise plus shipping | Pricing 7: tax on "discounted merchandise plus shipping" | `PricingService.java:44` taxes merchandise only | Every taxable order with paid shipping comes out wrong by a few cents | **Defect** | `PricingServiceTest$Tax.taxIncludesShipping`, 9 rows of `PricingPairwiseTest.pairwiseQuote` |
| R7 | Rounding with HALF_UP | Pricing 8: only tax is rounded; total = merchandise + shipping + tax | `PricingService.java:44–47` | ★ Tax is calculated from unrounded merchandise but the total adds rounded merchandise, so totals can be off by a cent | Not a spec defect; the spec is silent on merchandise rounding (assumption A1) | `PricingServiceTest$Tax` rounding rows (pass) |
| R8 | Provinces ON, BC, AB only | Input constraints: supported provinces are ON, BC and AB | `PricingService.java:56` | ★ Accepts lowercase `"on"` but rejects `" ON"`. The spec doesn't say which is right | Not a defect (assumption A2); lowercase and padded codes are not tested | Not tested beyond ON/BC/AB and rejected codes |
| R9 | Exactly-available stock is valid | Ordering 1: "exactly the available quantity is valid" | `OrderService.java:23` uses `<=` | Off-by-one that refuses valid orders | **Defect** | `service.OrderServiceTest.orderingExactlyAvailableStockIsAccepted` |
| R10 | Reserve stock only after payment succeeds | Ordering 4 and 5: reserve "only after payment authorization succeeds"; declined → inventory unchanged | `OrderService.java:29` reserves before line 31 asks for payment | A declined payment still uses up stock | **Defect** | `service.OrderServiceTest.declinedPaymentLeavesStockUnchanged`, `OrderIntegrationTest.declinedPaymentDoesNotChangeRealInventory` |
| R11 ★ | Same product on two cart lines | Ordering 1 and 2: every item needs sufficient inventory; if not, no payment and inventory unchanged | `OrderService.java:23` checks each line separately | Lines of 6 + 6 against stock of 10 both pass the check. The second `reserve` then throws, leaving the first reservation in place with no result returned | **Defect** (assumption A3) | `OrderIntegrationTest.sameProductOnTwoLinesIsCheckedAsATotal` |
| R12 ★ | Payment gateway throws an exception | Not in the spec | Not handled | Stock is already reserved, and the exception reaches the caller | Out of scope; residual risk | None (out of scope) |
| R13 | Input checks (empty cart, nulls, quantity, price) | Input constraints: ≥ 1 item, positive quantity, nonnegative price, supported province | Records plus `PricingService.java:17–19` | Each check is an untested branch. `customerId` is never checked at all | No defect found: constructor and input tests pass. `customerId` and coupon-field checks are not spec requirements | `ProductTest`, `CartItemTest`, `CouponTest` (pass) |

## Assumptions where the spec is silent

- **A1 Rounding.** Merchandise is compared with the $50 and $100 thresholds unrounded, as the spec states no earlier rounding. Only tax must be rounded HALF_UP. Totals must equal the reported merchandise + shipping + tax.
- **A2 Provinces.** Only the exact codes `ON`, `BC` and `AB` must be supported; any other value may be rejected. Accepting `"on"` is lenient extra behaviour, not a defect.
- **A3 Repeated products.** "Sufficient inventory" means the total quantity of a product across all cart lines must not exceed its stock.
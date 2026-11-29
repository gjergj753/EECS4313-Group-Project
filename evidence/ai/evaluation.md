# Section 8: AI-Assisted Testing Experiment

## 1. Setup

| Item                                                                | Value                                                                                                                                                                                                                                                                                                                                                                                                                                |
|---------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AI tool and version                                                 | ChatGPT-6 by OpenAI on 24/11/2026                                                                                                                                                                                                                                                                                                                                                                                                    |
| Target under test                                                   | `OrderService.placeOrder`, `InMemoryInventory`                                                                                                                                                                                                                                                                                                                                                                                       |
| Material given to the AI                                            | PROJECT_SPECIFICATION.md \ src/main/java/edu/testing/quickcart/service/OrderService.java \ src/main/java/edu/testing/quickcart/service/InventoryService.java \ src/main/java/edu/testing/quickcart/service/PaymentGateway.java \ src/main/java/edu/testing/quickcart/service/OrderResult.java \ src/main/java/edu/testing/quickcart/infra/InMemoryInventory.java \ src/main/java/edu/testing/quickcart/service/PricingService.java \ | |
| Edits made before running | added `mockito-junit-jupiter` to the pom)                                                                                                                                                                                                                                                                                                                                                                                            |
| Generated files                                                     | `ai/OrderServiceTest.java`, `ai/InMemoryInventoryTest.java`                                                                                                                                                                                                                                                                                                                                                                          |
| Baseline for comparison                                             | Hand-written suite (`infra/InMemoryInventoryTest`, TODO: `OrderServiceTest`)                                                                                                                                                                                                                                                                                                                                                         |


## 2. Prompt used

```
Below is a behavioural specification and the Java source for part of a small ordering system.
Write JUnit 5 tests (with Mockito where appropriate) for OrderService.placeOrder and
InMemoryInventory. Treat the specification as authoritative: if the code and the specification
disagree, write the test according to the specification. Cover boundary values, error cases
and the interactions with PaymentGateway. Output complete, compilable Java test classes only.
```

## 3. What the AI produced

| File | Tests | Technique used |
|---|---|---|
| `OrderServiceTest` | 10 | Mockito mocks, `InOrder`, `never()` |
| `InMemoryInventoryTest` | 12 | Plain JUnit, state assertions, no parameterization |


## 4. Evaluation

### 4.1 What the AI did well
  - Oracles followed the spec (stock == qty expects `ACCEPTED`).
  - State checked after failures in the inventory tests.
  - `InOrder` used meaningfully for "pay, then reserve."

### 4.2 Useful cases we had not considered
- The 2-item-partial-stock test (one item available, one not)

### 4.3 Important cases it missed
- R11: same product on two cart lines (every multi-item test uses P001 + P002).
- Lower valid boundary `reserve(1)`.

### 4.4 Redundant, invalid or misleading tests
| Test                                                                       | Problem                                                                        |
|----------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| `exceedsAvailableStock` (11) and `notChangeStockWhenReservationFails` (15) | Same equivalence class                                                         |
| Tests 5, 6, 10 in `OrderServiceTest`                                       | Three tests for the same R10 defect                                            |
| Test 8 (shouldCallPricingServiceBeforeCheckingInventory)                   | Not in the spec; passes on buggy and fixed code; breaks on a harmless refactor |
| Test 9 (shouldNotReserveInventoryWhenPaymentIsDeclined)                    | Intended for R10, but R9 fails first and masks it                              |
| Mocks of `CartItem`, `Product`, `OrderQuote` , `PricingService`            | Plain records; mocking adds no value                                           |

### 4.5 Were the oracles correct?
| Test | Oracle source | Correct per spec? |
|---|---|---|
| Exactly available -> `ACCEPTED` | Spec, Ordering 1 | Yes |
| Reserve only after payment | Spec, Ordering 4 | Yes |
| Message strings | Code | Not specified |
| `reserve(0)` throws `IllegalArgumentException` | Code | Spec silent on `reserve` |

### 4.6 Did the tests detect defects? 

| # | Test | Result on unmodified SUT                                        | Defect |
|---|---|-----------------------------------------------------------------|---|
| 1 | shouldAcceptOrderWhenInventoryIsExactlyAvailable | FAIL: ACCEPTED expected, got OUT_OF_STOCK                       | R9 |
| 5 | shouldReturnPaymentDeclinedWhenAuthorizationFails	 | FAIL: never().reserve but reserve was called at OrderService:29 | R10 |
| 6 | shouldReserveInventoryOnlyAfterPaymentSucceeds | FAIL: reserve must come after authorize                         | R10 |
| 9 | shouldNotReserveInventoryWhenPaymentIsDeclined | FAIL (wrong reason)                                             | R9 masks R10 |
| 10 | shouldReserveAllItemsAfterSuccessfulPayment | FAIL:same reservation ordering failure                          | R10 |
| 2, 3, 4, 7, 8 | | pass                                                            | n/a |

R11 detected: **No.**

### 4.7 Structural coverage (JaCoCo)

| Run | Instructions | Branches | Lines | Methods | Classes |
|---|---|---|---|---|---|
| Baseline (hand-written only) | 522/522 (100%) | 52/52 (100%) | 77/77 | 17/17 | 10/10 |
| Baseline + AI tests | 522/522 (100%) | 52/52 (100%) | 77/77 | 17/17 | 10/10 |
| **Change from AI tests** | **0** | **0** | **0** | **0** | **0** |

Per package (identical in both runs, all 100%):

| Package | Instructions | Branches |
|---|---|---|
| `service` | 336 | 34 |
| `model` | 141 | 14 |
| `infra` | 45 | 4 |

Interpretation:
- **Ceiling effect.** The baseline already reaches 100% instruction and branch coverage, so the AI tests *cannot* improve structural coverage, and any claim that they did would be wrong.
- **Coverage does not equal effectiveness.** With 100% coverage, PIT (4.8) still shows 4 surviving mutants, so the baseline executes all the code without checking everything it should.

### 4.8 Mutation testing (PIT)

> PIT needs a green baseline. Tagged the defect-exposing tests so the default build is green.

| Run | Mutants killed | Mutation coverage | Test strength | PIT line coverage |
|---|---|---|---|---|
| Baseline (hand-written only) | 27/31 | 87% | 87% | 58/58 (100%) |
| Baseline + AI tests | 27/31 | 87% | 87% | 58/58 (100%) |
| **Change from AI tests** | **0** | **0** | **0** | **0** |

By package (identical in both runs):

| Package | Classes | Mutation coverage |
|---|---|---|
| `infra` | 1 | 7/7 (100%) |
| `service` | 2 | 20/24 (83%) |

**Survivors (4, all in `service`).**

| # | Location | Mutator | Relation to the spec                                                            | Verdict                                                                              |
|---|---|---|---------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| 1 | `OrderService` l.23 | changed conditional boundary (`<=` to `<`) | Mutated code is the **specified** R9 behavior                                   | Excluded exact-stock tests would kill it **once the defect is fixed** (patched copy) |
| 2 | `PricingService` l.24 | boundary (`>` to `>=`), | Mutated code is the **specified** R1 behavior                                   | Excluded quantity-10 case would kill it once fixed                                   |
| 3 | `PricingService` l.40 | boundary (`>` to `>=`), | Mutated code is the **specified** R5 behavior                                   | Excluded 100.00 case would kill it once fixed                                        |
| 4 | `PricingService` l.37 | boundary (`<` to `<=`), | Differs only when merchandise is exactly 0, and both versions still return 0.00 | does not produce observable difference in behaviour - **equivalent**                 |

Interpretation:
- **Three of four survivors mark seeded defects, not weak tests.** They survive only because the tests that separate buggy from specified behavior are excluded to give PIT a green baseline.
- **Previously surviving mutants killed by the AI tests: 0.** The AI test that would kill #1 (exact stock) is tagged `defect` and excluded. Note that on the current code it cannot kill #1 even if included: that mutant *is* the specified behavior, so the test fails on the original and passes on the mutant. #2 to #4 are in `PricingService`, which the AI suite mocks, so they are out of its reach.
- **No default PIT mutator resembles R2, R6, R10 or R11** (a swapped comparison method, a missing operand, reordered calls, missing aggregation), so those defects produced no mutants at all.

### 4.9 Problems that stopped or weakened the tests and how we fixed them
- Added the missing`mockito-junit-jupiter dependency`, because the output doesn't compile without it.
- Strict-stubs `UnnecessaryStubbingException` in the out-of-stock tests (the `quote.total()` stub is never reached). Made the `quote.total()` stub lenient.
- Defect-exposing tests were not tagged. Added `@Tag("defect")`.

## 5. Trust verdict

**Would we trust these tests without human review?** No.

Reasons:
- It was told which side to believe when code and spec disagree.
- It missed R11 and over-mocked value types.
- Oracles drawn from the code, not the spec, are not trustworthy on code we suspect is wrong.


## 6. Artifacts

- `evidence/ai/prompts.md`
- `evidence/ai/relevant-output.md`
- `src/test/java/edu/testing/quickcart/ai/`
- `evidence/coverage/`
- `evidence/mutation/`

# Day 4 — Bug Reporting, Severity and Priority

## 1. Test Overview

- Application: SauceDemo
- URL: https://www.saucedemo.com/
- Account: problem_user
- Feature: Product inventory and shopping cart
- Testing type: Exploratory testing

## 2. BUG-001 — Same Image Used for Different Products

**Steps to reproduce**
1. Log in as problem_user.
2. Navigate to Products.
3. Inspect Sauce Labs Backpack and Sauce Labs Bike Light.
4. Compare their image src attributes.

**Expected result:** Each product should display its corresponding image.

**Actual result:** Both products reference the same image:

`https://www.saucedemo.com/assets/sl-404-Cq1a9k9X.jpg`

Their alt attributes are different:
- Sauce Labs Backpack
- Sauce Labs Bike Light

**Severity:** Medium (provisional)

**Priority:** P2 (provisional)

**Status:** Observed; matching image source confirmed. Expected image assets still need verification.

## 3. BUG-002 — Add to Cart Fails for Some Products

**Steps to reproduce**
1. Log in as problem_user.
2. Navigate to Products.
3. Click Add to cart for Sauce Labs Bolt T-Shirt.
4. Observe the button and cart badge.
5. Open the cart and check whether the product appears.
6. Repeat with Sauce Labs Fleece Jacket.
7. Repeat with Test.allTheThings() T-Shirt (Red).

**Expected result:** Selected products should be added to the cart, the cart badge should increase, and the button should change to Remove.

**Actual result:**
- Sauce Labs Bolt T-Shirt: Button unchanged, badge unchanged, product absent from cart.
- Sauce Labs Fleece Jacket: Button unchanged, badge unchanged, product absent from cart.
- Test.allTheThings() T-Shirt (Red): Button unchanged, badge unchanged, product absent from cart.

**Severity:** High (provisional; core shopping functionality is affected).

**Priority:** P1 or P2 depending on release impact and team urgency.

**Status:** Reproduced with two products using problem_user.

## 4. Additional Testing Observations

| Product | Button | Badge | Cart |
|---|---|---|---|
| Sauce Labs Backpack | Remove | Increased | Present |
| Sauce Labs Bike Light | Remove | Increased | Present |
| Sauce Labs Bolt T-Shirt | Add | Unchanged | Absent |
| Sauce Labs Fleece Jacket | Add | Unchanged | Absent |
| Sauce Labs Onesie | Remove | Increased | Present |
| Test.allTheThings() T-Shirt (Red) | Add | Unchanged | Absent |

- No Console errors observed during the investigation.
- No relevant Network requests or errors observed during cart interactions.
- Frontend state changes may occur without backend API requests.
- Root cause has not been established.

## 5. Concepts Learned

- A bug report needs reproducible steps.
- Expected and actual results must be separate.
- Severity describes impact; priority describes urgency.
- Button state, cart badge, and cart contents should be checked independently.
- A UI defect does not always produce a Console or Network error.
- Root cause must not be guessed without evidence.

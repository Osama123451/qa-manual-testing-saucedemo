# Real Bug Reports - Found by Manual Testing

## Bug 1: Product image broken for problem_user

**Title:** [Products] Sauce Labs Backpack image shows broken image for problem_user

**Steps:**
1. Login with problem_user / secret_sauce
2. Go to Products page
3. Look at Sauce Labs Backpack image

**Expected:** All product images should load correctly
**Actual:** Backpack image is broken / shows wrong image
**Severity:** Medium
**Environment:** Mobile - Chrome - Android

---

## Bug 2: Sorting Z to A is incorrect for problem_user

**Title:** [Sorting] Product sorting Z to A does not sort correctly

**Steps:**
1. Login with problem_user / secret_sauce
2. Click Sort dropdown
3. Select Name (Z to A)

**Expected:** Products sorted from Z to A
**Actual:** Products order is incorrect / not sorted properly
**Severity:** Low

---

## Bug 3: Cart badge not updating correctly for problem_user

**Title:** [Cart] Cart badge does not update after adding product

**Steps:**
1. Login with problem_user / secret_sauce
2. Add Sauce Labs Bike Light to cart

**Expected:** Cart badge shows 1
**Actual:** Cart badge stays empty / shows wrong number
**Severity:** Medium

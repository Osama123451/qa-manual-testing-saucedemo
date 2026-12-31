# Manual Test Cases — SauceDemo

**Application:** [SauceDemo](https://www.saucedemo.com/)  
**Test type:** Manual functional testing with a mobile-browser focus  
**Execution note:** Record device, operating system, browser/version, date, and actual result for each run. Unless specified, start from the login page and use the standard demo account `standard_user` with password `secret_sauce`.

| ID | Area | Test case | Preconditions | Steps | Expected result |
|---|---|---|---|---|---|
| TC-LOGIN-01 | Login | Log in with valid credentials | User is on the login page. | 1. Enter `standard_user`. 2. Enter `secret_sauce`. 3. Tap **Login**. | The products page opens and displays the product list. |
| TC-LOGIN-02 | Login | Submit with both fields empty | User is on the login page. | 1. Leave username and password empty. 2. Tap **Login**. | Login is rejected and a required-username validation message is displayed. |
| TC-LOGIN-03 | Login | Submit with an empty password | User is on the login page. | 1. Enter `standard_user`. 2. Leave password empty. 3. Tap **Login**. | Login is rejected and a required-password validation message is displayed. |
| TC-LOGIN-04 | Login | Submit an unknown username | User is on the login page. | 1. Enter an invalid username. 2. Enter `secret_sauce`. 3. Tap **Login**. | Login is rejected and a clear authentication error is displayed. |
| TC-LOGIN-05 | Login | Submit an incorrect password | User is on the login page. | 1. Enter `standard_user`. 2. Enter an incorrect password. 3. Tap **Login**. | Login is rejected and an authentication error is displayed without opening the products page. |
| TC-CART-01 | Cart | Add one product from the products page | User is logged in; cart is empty. | 1. Tap **Add to cart** on a product. 2. Observe its button and the cart icon. | The selected product is added once, the button changes to **Remove**, and the cart badge shows `1`. |
| TC-CART-02 | Cart | Add multiple different products | User is logged in; cart is empty. | 1. Add two different products. 2. Tap the cart icon. | Both selected products appear in the cart and the badge reflects two items. |
| TC-CART-03 | Cart | Remove an item from the cart | User is logged in; at least one product is in the cart. | 1. Open the cart. 2. Tap **Remove** for one item. | The item is removed, the remaining cart contents and badge update correctly, and the layout remains usable on mobile. |
| TC-CART-04 | Cart | Continue shopping from the cart | User is logged in; cart is open. | 1. Tap **Continue Shopping**. | The products page opens and existing cart contents are retained. |
| TC-CART-05 | Cart | Proceed to checkout with a populated cart | User is logged in; at least one product is in the cart. | 1. Open the cart. 2. Tap **Checkout**. | The checkout information form opens and the cart selection is retained for the order. |
| TC-CHECKOUT-01 | Checkout | Complete checkout with valid information | User is logged in; cart contains a product. | 1. Open the cart and tap **Checkout**. 2. Enter first name, last name, and postal code. 3. Tap **Continue**. | The order overview opens and displays the selected item and entered customer details as applicable. |
| TC-CHECKOUT-02 | Checkout | Continue with all checkout fields empty | User is on the checkout information form. | 1. Leave all fields empty. 2. Tap **Continue**. | Checkout does not advance and a required first-name validation message is displayed. |
| TC-CHECKOUT-03 | Checkout | Continue without a first name | User is on the checkout information form. | 1. Leave first name empty. 2. Enter last name and postal code. 3. Tap **Continue**. | Checkout does not advance and a required first-name validation message is displayed. |
| TC-CHECKOUT-04 | Checkout | Continue without a last name | User is on the checkout information form. | 1. Enter first name. 2. Leave last name empty. 3. Enter postal code. 4. Tap **Continue**. | Checkout does not advance and a required last-name validation message is displayed. |
| TC-CHECKOUT-05 | Checkout | Continue without a postal code | User is on the checkout information form. | 1. Enter first and last names. 2. Leave postal code empty. 3. Tap **Continue**. | Checkout does not advance and a required postal-code validation message is displayed. |
| TC-CHECKOUT-06 | Checkout | Review order items and total | User has completed checkout information and is on the order overview. | 1. Review item names, quantities, and prices. 2. Review subtotal, tax, and total. | The overview matches the cart; displayed totals are calculated consistently from the listed item prices and tax. |
| TC-CHECKOUT-07 | Checkout | Finish a valid order | User is on the order overview with valid checkout information. | 1. Tap **Finish**. | A confirmation page appears indicating the order is complete. |
| TC-LOGOUT-01 | Logout | Log out from the navigation menu | User is logged in. | 1. Open the navigation menu. 2. Tap **Logout**. | The login page appears and the authenticated shopping view is no longer displayed. |
| TC-LOGOUT-02 | Logout | Verify login is required after logout | User has logged out. | 1. Observe the page after logout. 2. Attempt to open the products page using the browser's back button. | The user remains logged out; protected content is not available without signing in again. |
| TC-LOGOUT-03 | Logout | Log in again after logout | User has logged out and is on the login page. | 1. Enter valid demo credentials. 2. Tap **Login**. | A new authenticated session opens and the products page is usable. |

## Execution record

**Test Run 1**
- Date: 31 Dec 2026
- Device: Android Mobile - Chrome
- Tester: Junior SQA
- Account used: standard_user / problem_user

**Result:**
- Total: 20 Test Cases
- Pass: 18
- Fail: 2
- Bugs found: 3

**Bugs:**
See details in Bug-Reports.md

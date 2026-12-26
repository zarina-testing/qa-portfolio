Bug Report BR-003

Title: Checkout is allowed with an empty cart

Environment: Web application
Severity: Medium
Priority: Medium
Status: New

Preconditions

The user is logged in. The shopping cart is empty.

Steps to Reproduce

1. Open the shopping cart.
2. Make sure the cart is empty.
3. Click the Checkout button.

Expected Result

The application should display a warning message and prevent the user from proceeding to checkout.

Actual Result

The application redirects the user to the Your Information page despite the empty cart. 

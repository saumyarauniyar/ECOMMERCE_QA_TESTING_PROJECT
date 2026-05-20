# BUG-002 Quantity Field is Non-Editable in Cart

**Severity:** High (Prevents users from adjusting order volume)
**Priority:** Medium

## Description
In the Shopping Cart page, the 'Quantity' field is a static box. Users cannot click to type a different number or see any plus/minus buttons to adjust the amount od items they want to purchase.

## Steps to Reproduce
1. Navigate to 'https://automationexercise.com/view_cart'.
2. Locate an item in the cart (e.g., "Blue Top").
3. Attempt to click on the number in the **Quantity** column to change it.

## Expected Result
The quantity should be an input field or have adjustment buttons(up/down arrows) to allow the user to change the order count.

## Actual Result
The field is non-responsive/static. The user is forced to keep whatever quantity was originally added.


## Evidence 
![Cart Bug Screenshot](../Screenshots/cart_bug.png)


# BUG-001 : Missing Data Validation in Signup Form

**Severity:** Medium
**Priority:** High

## Description
The user registration fails to validate data types in the Address section. It allows alphabetic characters in the Zipcode field and numeric characters in the City field.

## Steps to Reproduce 
1. Go to 'https://automationexercise.com/login'.
2. Start signup with a new name and email.
3. In the 'Address Information' section:
   - Enter letters (e.g., "Asuran") in **Zipcode**.
   - Enter numbers (e.g., "273001") in **City**.
4. Click 'Create Account'.


## Expected Result
The system should reject the entry and show a validation error.

## Actual Result
The account is successfully created and saved with invalid data.


## Evidence
![Signup Bug Screenshot](../Screenshots/signup_bug.png)
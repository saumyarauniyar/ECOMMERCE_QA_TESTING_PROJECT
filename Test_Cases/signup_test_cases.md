# Test Case: Signup Data Validation
**Module:** User Registration

##Description
Check if the signup form correctly validates data types for the Zipcode and City fields.

## Steps to Reproduce
1. Open the browser and go to 'https://automationexercise.com/'
2. Click on **'Signup / Login'**
3. Enter a Name and Email to start the signup.
4. On the detailed form:
   - Enter letters (e.g., "asuran") in the **Zipcode** field.
   - Enter numbers (e.g., "273001") in the **City** field.
5. Click **'create Account'**.

## Expected Result
- The system should show a validation error for the Zipcode and City fields.
- The account should **not** be created with invalid data.

## Actual Result
- **Status:** Failed 
- **Observation:** The system allowed alphabetric characters in Zipcode and numeric characters in City,
- **Final Result:** Account was created successfully despite invalid data formats.
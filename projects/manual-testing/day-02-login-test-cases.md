# Day 2 — SauceDemo Login Test Cases

## 1. Test Overview

- Application: SauceDemo
- URL: https://www.saucedemo.com/
- Feature: Login
- Testing type: Manual functional testing

## 2. Test Scenarios

1. Verify login with valid credentials.
2. Verify login with an invalid password.
3. Verify login with empty credentials.
4. Verify login when username is missing.

## 3. Test Execution Results

| Test Case | Expected Result | Actual Result | Status |
|---|---|---|---|
| TC-01 | Navigate to Products page | Login successful | PASS |
| TC-02 | Reject invalid password | Epic sadface: Username and password do not match any user in this service | PASS |
| TC-03 | Show required-field validation | Epic sadface: Username is required | PASS |
| TC-04 | Show username validation | Epic sadface: Username is required | PASS |

## 4. Execution Summary

- Total test cases: 4
- Passed: 4
- Failed: 0
- Not run: 0

## 5. Testing Concepts Learned

- A test scenario describes what behavior needs testing.
- A test case describes exact steps, test data, and expected results.
- Positive testing verifies valid inputs.
- Negative testing verifies invalid inputs.
- A test passes when actual behavior matches expected behavior.

## 6. Important Learning

An error message does not automatically mean that the application has a defect.

For negative test cases, rejecting invalid input is the expected behavior.

HTTP status codes alone also do not prove that a business operation succeeded. The response body and expected business outcome must be checked.
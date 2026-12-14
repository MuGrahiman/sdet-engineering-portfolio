# Day 3 — Boundary Value Analysis and Exploratory Input Testing

## 1. Test Overview

- Application: SauceDemo
- URL: https://www.saucedemo.com/
- Feature: Login
- Testing type: Exploratory negative input testing and introductory Boundary Value Analysis
- Reference username: `standard_user`
- Reference password: `secret_sauce`

## 2. Test Cases and Execution Results

| ID | Test Input | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| BVA-01 | Valid credentials (12 characters each) | Login succeeds | User successfully navigated to the Products page | PASS |
| BVA-02 | Username: `standard_use` | Login rejected | Epic sadface: Username and password do not match any user in this service | PASS |
| BVA-03 | Username: `standard_userx` | Login rejected | Epic sadface: Username and password do not match any user in this service | PASS |
| BVA-04 | Password: `secret_sauc` | Login rejected | Epic sadface: Username and password do not match any user in this service | PASS |
| BVA-05 | Password: `secret_saucex` | Login rejected | Epic sadface: Username and password do not match any user in this service | PASS |
| BVA-06 | Username: three spaces | Login rejected | Epic sadface: Username and password do not match any user in this service | PASS |

## 3. Execution Summary

- Total test cases: 6
- Passed: 6
- Failed: 0
- Not run: 0

## 4. Observations

1. Valid credentials successfully opened the Products page.
2. Modified usernames were rejected.
3. Modified passwords were rejected.
4. A username containing only spaces was rejected.
5. The same generic authentication error appeared for the invalid credential combinations.

## 5. Testing Concepts Learned

- Boundary Value Analysis (BVA) focuses on values at and around known input boundaries.
- Equivalence Partitioning (EP) divides inputs into groups expected to behave similarly.
- Negative testing verifies that invalid inputs are rejected.
- Actual results must be compared with expected results before assigning Pass or Fail.
- Exact error messages should be recorded as test evidence.

## 6. Testing Limitation

SauceDemo's exact minimum and maximum username/password length requirements were not established during this exercise.

The 11, 12, and 13-character checks are exploratory tests around known valid credentials. They do not prove the application's formal input boundaries.

## 7. Important Learning

An application displaying an error does not automatically mean the test failed.

When the expected behavior is rejection of invalid credentials, and the application correctly rejects them, the negative test passes.

For formal Boundary Value Analysis, the application's input limits must first be known or established from documented requirements.
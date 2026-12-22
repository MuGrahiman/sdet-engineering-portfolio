# Day 6 — API Testing: HTTP Methods and Status Codes

## 1. Test Overview

- **Application:** Restful Booker
- **Base URL:** https://restful-booker.herokuapp.com
- **Testing Tool:** Postman
- **Testing Type:** API Functional Testing
- **HTTP Method Tested:** GET
- **Date:** 22 December 2026

## 2. API Test Execution

### TC-01: API Health Check

- **Endpoint:** `/ping`
- **Method:** GET
- **Expected Result:** API responds successfully to the health-check request.
- **Actual HTTP Status:** 201 Created
- **Actual Response Body:** `Created`
- **Response Time:** 3.22 seconds
- **Result:** PASS

### TC-02: Retrieve All Booking IDs

- **Endpoint:** `/booking`
- **Method:** GET
- **Expected Result:** API returns a JSON array containing booking IDs.
- **Actual HTTP Status:** Successful response; exact status code not recorded.
- **Actual Response Body:**

```json
[
  {
    "bookingid": 1
  },
  {
    "bookingid": 2
  }
]
```

- **Observed Response Structure:** JSON array.
- **Booking ID Field:** Present in each observed object.
- **Approximate Number of Booking Records:** 4,334
- **Response Time:** Not recorded.
- **Result:** PASS

### TC-03: Retrieve Booking by ID

- **Endpoint:** `/booking/2057`
- **Method:** GET
- **Booking ID:** 2057
- **Expected Result:** API returns the booking details associated with the requested ID.
- **Actual HTTP Status:** Not recorded.
- **Actual Response Body:**

```json
{
  "firstname": "Josh",
  "lastname": "Allen",
  "totalprice": 111,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2018-01-01",
    "checkout": "2019-01-01"
  },
  "additionalneeds": "super bowls"
}
```

- **Response Time:** Not recorded.
- **Result:** Response body received; HTTP status verification not recorded.

### TC-04: Retrieve a Nonexistent Booking

- **Endpoint:** `/booking/999999999`
- **Method:** GET
- **Expected Result:** HTTP 404 Not Found.
- **Actual HTTP Status:** 404 Not Found
- **Actual Response Body:** `Not Found`
- **Response Time:** 3.13 seconds
- **Result:** PASS

## 3. Execution Summary

| Test Case | Description | Result |
|---|---|---|
| TC-01 | API Health Check | PASS |
| TC-02 | Retrieve All Booking IDs | PASS |
| TC-03 | Retrieve Booking by ID | Status verification not recorded |
| TC-04 | Retrieve Nonexistent Booking | PASS |

- **Total Test Cases:** 4
- **Passed:** 3
- **Pending verification:** 1

## 4. HTTP Concepts Learned

### HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Create a resource |
| PUT | Replace or update an existing resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

### Important HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

## 5. Important API Testing Learnings

1. An API endpoint identifies the resource or operation being requested.
2. An HTTP method identifies the intended operation.
3. Request headers provide additional information to the server.
4. A request body contains data sent to the server when required.
5. A response contains an HTTP status code and response data.
6. HTTP success does not automatically mean business success.
7. API tests should validate status codes, response structure, and response content.
8. Negative testing verifies how an API handles invalid requests.

### HTTP Success vs Business Failure

An API may return HTTP 200 while its response indicates a business failure.

Example:

```json
{
  "success": false,
  "message": "Invalid credentials"
}
```

If successful login was expected, the test must FAIL even though the HTTP request returned 200 OK.

### Negative Testing Example

When requesting a booking that does not exist:

- Expected result: HTTP 404 Not Found.
- Actual result: HTTP 404 Not Found.
- Test result: PASS.

An error response can be the correct expected behavior.

## 6. Key Takeaway

API testing is not just about checking whether a server responds.

A tester must understand the endpoint, HTTP method, request data, response status, response structure, and expected business behavior.

A good API test verifies that the application behaves according to its API contract, including when requests contain invalid or nonexistent resources.

---

**Portfolio:** SDET Engineering Portfolio  
**Module:** API Testing Fundamentals  
**Day:** 6  
**Status:** Execution documented;
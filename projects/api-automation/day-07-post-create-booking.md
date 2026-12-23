# Day 7 — API POST Testing: Create a Booking

## Objective

Verify that the Restful Booker API creates a booking using a valid JSON request payload and allows the created booking to be retrieved.

## Test Environment

- Application: Restful Booker
- API Base URL: `https://restful-booker.herokuapp.com`
- Tool: Postman
- Content-Type: application/json

## TC-01: Create Booking With Valid Data

### Request

- Method: POST
- Endpoint: `/booking`

### Request Payload

```json
{
  "firstname": "Test",
  "lastname": "User",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "Breakfast"
}
```

### Expected Result

- API returns a successful HTTP status.
- Response contains a generated booking ID.
- Response contains the submitted booking details.
- Response is in JSON format.

### Actual Result

- HTTP Status: 200 OK
- Booking ID: 150
- Response Format: JSON
- Returned booking details matched the submitted payload.

### Test Result

**PASS**

### Response Body

```json
{
  "bookingid": 150,
  "booking": {
    "firstname": "Test",
    "lastname": "User",
    "totalprice": 150,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2026-12-25",
      "checkout": "2026-12-28"
    },
    "additionalneeds": "Breakfast"
  }
}
```

## TC-02: Retrieve the Newly Created Booking

### Request

- Method: GET
- Endpoint: `/booking/150`

### Expected Result

- API returns HTTP 200 OK.
- Response contains the booking details associated with booking ID 150.
- Retrieved values match the original POST request payload.

### Actual Result

- HTTP Status: 200 OK
- Response Format: JSON
- Retrieved booking details matched the original POST request payload.

### Response Body

```json
{
  "firstname": "Test",
  "lastname": "User",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "Breakfast"
}
```

### Test Result

**PASS**

## Execution Summary

| Test Case | Description | Result |
|---|---|---|
| TC-01 | Create booking using POST | PASS |
| TC-02 | Retrieve created booking using GET | PASS |

**Total Test Cases:** 2  
**Passed:** 2  
**Failed:** 0

## Skills Practiced

- HTTP POST requests
- HTTP GET requests
- JSON request payloads
- Content-Type header
- HTTP status code validation
- Response body validation
- API resource creation
- POST and GET verification
- Data consistency validation
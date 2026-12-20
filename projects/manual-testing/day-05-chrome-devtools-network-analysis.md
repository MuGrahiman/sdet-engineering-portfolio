# Day 5 — Chrome DevTools Network Analysis

## 1. Test Overview

- **Application:** SauceDemo
- **URL:** https://www.saucedemo.com/
- **Browser:** Google Chrome
- **Testing Tool:** Chrome DevTools
- **Account:** `standard_user`
- **Features Investigated:** Login behavior, product images, Network requests, and Console errors

## 2. Login Investigation

### Observations

- Opened SauceDemo and logged in using the `standard_user` account.
- Successfully reached the Products page.
- Inspected the Network panel during login.
- A Fetch/XHR login request was not observed.
- A new Document request after login was not observed.

### Findings

The absence of a new Document request does not necessarily indicate a problem. Modern Single Page Applications (SPAs) can navigate between screens without requesting a completely new HTML document.

The application may update its interface through client-side JavaScript.

The authentication mechanism could not be determined from the requests observed during this investigation.

**Login investigation limitation:**
- Login HTTP status: Not captured.
- Login response body: Not captured.
- Authentication request details: Not observed.

## 3. Product Image Investigation

Inspected the product image requests using Chrome DevTools → Network.

### Image Request Observations

| Product | Image URL | Method | HTTP Status |
|---|---|---|---|
| Sauce Labs Backpack | `https://www.saucedemo.com/assets/sauce-backpack-1200x1500-CjRW-Djj.jpg` | GET | 200 OK |
| Sauce Labs Bike Light | `https://www.saucedemo.com/assets/bike-light-1200x1500-DxcZRFOA.jpg` | GET | 200 OK |

### Verified Findings

- Different image URLs were observed for the two products.
- Both image requests returned **HTTP 200 OK**.
- Both requests used the **GET** method.
- Both image previews displayed the correct product images.

### Conclusion

The browser successfully retrieved both product images for `standard_user`. No image-loading failure was observed during this investigation.

**Technical distinction:**
- GET is the HTTP request method.
- The Network panel's Type column identifies the resource type, such as `img`.
- The HTTP status indicates the result of the resource request.

## 4. Console Error Investigation

The following errors were observed in Chrome DevTools Console.

### Error 1 — Unique Events Submission

- **Request Method:** POST
- **External Service:** `events.backtrace.io`
- **Endpoint:** `/api/unique-events/submit`
- **HTTP Status:** 401

### Error 2 — Summed Events Submission

- **Request Method:** POST
- **External Service:** `events.backtrace.io`
- **Endpoint:** `/api/summed-events/submit`
- **HTTP Status:** 401

### Analysis

- Both requests were sent to an external event-reporting service.
- HTTP 401 indicates that the request lacks valid authentication credentials for the requested resource.
- These errors do not automatically prove that SauceDemo login or product functionality is broken.
- No evidence currently connects these external service errors to the login behavior.
- The root cause has not been established.

### Conclusion

The observed errors belong to requests targeting an external event-reporting service. Their impact on SauceDemo's core functionality was not established during this investigation.

## 5. Testing Concepts Learned

### Browser Network Requests

| Resource Type | Purpose |
|---|---|
| Document | Loads the HTML page |
| Script | Loads JavaScript files |
| Stylesheet | Loads CSS files |
| Img | Loads images |
| Fetch/XHR | Commonly used for API communication |

### Important HTTP Concepts

- **GET:** Requests data or a resource from a server.
- **POST:** Sends data to a server, often to create a resource or perform an operation.
- **200 OK:** The HTTP request succeeded.
- **401 Unauthorized:** The request lacks valid authentication credentials for the requested resource.
- **404 Not Found:** The requested resource could not be found.
- **500 Internal Server Error:** The server encountered an error while handling the request.

### Additional Learnings

1. A Document request loads the HTML page.
2. JavaScript can update a page without a new Document request.
3. Modern frontend applications can update the UI through client-side state management without sending a new HTTP request for every interaction.
4. A cart update does not necessarily require a new Fetch/XHR request.
5. HTTP 200 alone does not prove that the business operation succeeded.
6. API response data must also be checked.

### Example: HTTP Success vs Business Failure

Consider an API response:

```json
{
  "success": false,
  "message": "Invalid credentials"
}
```

If successful login was expected, the test must **FAIL**, even if the HTTP status is 200.

This demonstrates the difference between HTTP-level success and business-level success.

## 6. Test Result vs Application Defect

A test should be marked **PASS** when the actual behavior matches the expected result.

A test should be marked **FAIL** when the actual behavior differs from the expected result.

An HTTP error does not automatically mean the application has a defect. The tester must investigate:

- Which request failed?
- What resource or service received the request?
- What HTTP status was returned?
- Does the error affect the feature under test?
- Is there evidence connecting the error to an actual application problem?

The tester should distinguish an application defect from an external service issue or an unrelated browser error.

## 7. Evidence

### Verified Network Evidence

| Product | Request Method | HTTP Status | Image Preview |
|---|---|---|---|
| Sauce Labs Backpack | GET | 200 OK | Correct product image displayed |
| Sauce Labs Bike Light | GET | 200 OK | Correct product image displayed |

### Verified Console Evidence

| External Endpoint | Request Method | HTTP Status |
|---|---|---|
| `/api/unique-events/submit` | POST | 401 |
| `/api/summed-events/submit` | POST | 401 |

### Evidence Directory

`projects/manual-testing/evidence/day-05/`

## 8. Key Takeaway

Chrome DevTools Network and Console panels help testers investigate how a web application communicates with servers, loads resources, and handles errors.

A good tester does not simply report every console error as a bug. They investigate the request, response, expected behavior, and actual user impact before deciding whether a defect exists.

---

**Portfolio:** SDET Engineering Portfolio  
**Module:** Manual Testing Fundamentals  
**Day:** 5  
**Status:** Testing investigation documented
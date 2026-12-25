# REST API Testing Portfolio — DummyJSON (Postman)

## Project Overview

Functional API testing of the [DummyJSON](https://dummyjson.com/) products endpoints using Postman, with JavaScript assertions for status codes, response structure, data types and error handling.

- **Application under test:** DummyJSON REST API
- **Testing types:** Functional, CRUD and negative testing
- **Tools:** Postman, VS Code, GitHub

## Results

| Test cases | Passed | Failed | Assertions passed | Bugs |
|---|---|---|---|---|
| 6 | 6 | 0 | 18/18 | 0 |

![Dashboard](docs/dashboard.png)

## Test Cases

| ID | Method | Endpoint | Scenario | Expected | Validation focus |
|---|---|---|---|---|---|
| TC-01 | GET | /products | List products | 200 | Array structure, required keys, response time |
| TC-02 | GET | /products/{id} | Get product by valid ID | 200 | Matching ID, fields, data types |
| TC-03 | GET | /products/999999 | Non-existent ID (negative) | 404 | Error message |
| TC-04 | POST | /products/add | Create product | 201 | Submitted fields and generated ID |
| TC-05 | PUT | /products/{id} | Update product | 200 | Updated fields in response |
| TC-06 | DELETE | /products/{id} | Delete product | 200 | `isDeleted: true`, `deletedOn` present |

> **Note:** DummyJSON simulates POST, PUT and DELETE. Changes are not persisted, so these tests validate the response only.

## Repository Structure

```
dummyjson-api-testing/
├── 01-test-plan/
├── 02-test-cases/
├── 03-bug-reports/
├── 04-evidences/
├── 05-postman-collection/
├── docs/
└── README.md
```

## How to Run

1. In Postman, click **Import** and select the JSON file in `05-postman-collection/`.
2. If the collection uses a base URL variable, set it to `https://dummyjson.com`.
3. Click **Run collection** to execute all requests and see the assertion results.

## Key Takeaways

- Postman assertions allow fast, repeatable regression checks without inspecting each payload by hand.
- Negative testing confirms that the API returns a clear status code and message for invalid IDs.

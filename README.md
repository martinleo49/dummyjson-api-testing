# REST API Testing Portfolio — DummyJSON (Postman)

Functional API testing of the [DummyJSON](https://dummyjson.com/) products endpoints with Postman: CRUD, negative scenarios and JavaScript assertions for status codes, fields, types and date formats.

## Results

10 test cases: 8 passed, 2 failed. 30 assertions: 26 passed, 4 failed.

![Dashboard](docs/dashboard.png)

| ID | Method | Endpoint | Scenario | Expected | Actual | Result |
|---|---|---|---|---|---|---|
| TC-01 | GET | /products | List Products | 200 | 200 | Pass |
| TC-02 | GET | /products/1 | Get Product by ID | 200 | 200 | Pass |
| TC-03 | GET | /products/999999 | Get Non-Existent Product | 404 | 404 | Pass |
| TC-04 | POST | /products/add | Create Product | 201 | 201 | Pass |
| TC-05 | PUT | /products/1 | Update Product | 200 | 200 | Pass |
| TC-06 | DELETE | /products/1 | Delete Product | 200 | 200 | Pass |
| TC-07 | POST | /products/add | Create Product Without Title | 400 | 201 | Fail |
| TC-08 | PUT | /products/999999 | Update Non-Existent Product | 404 | 404 | Pass |
| TC-09 | POST | /products/add | Create Product With Invalid Price | 400 | 201 | Fail |
| TC-10 | DELETE | /products/999999 | Delete Non-Existent Product | 404 | 404 | Pass |

The two failures show that the API accepts invalid input. See [observed limitations](03-bug-reports/observations.md). No confirmed bugs were logged.

## Repository Structure

- [01-test-plan](01-test-plan/) · [02-test-cases](02-test-cases/) · [03-bug-reports](03-bug-reports/)
- [04-evidences](04-evidences/) · [05-postman-collection](05-postman-collection/) · [docs](docs/)

## How to Run

1. In Postman, click **Import** and select both files in `05-postman-collection/` (collection and environment).
2. Select the **Dummyjson API** environment in the top-right selector.
3. Open the collection, click **Run**, keep the 10 requests selected and click **Start run**.

Expected: 26 passed and 4 failed (TC-07 and TC-09).

## Notes

- The 1500 ms limit is a threshold chosen for these functional runs. It is not a performance test or benchmark.
- DummyJSON simulates POST, PUT and DELETE: changes are not persisted, so these tests validate the response only.

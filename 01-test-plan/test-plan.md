# Test Plan: DummyJSON Products API

## Objective
Verify status codes and response data for CRUD and negative scenarios.

## Scope
**In:** list, get, create, update, delete, non-existent IDs and invalid input.

**Out:** authentication, load, security and other DummyJSON resources.

## Approach
Each test case has three assertions: status code, response time and response content. The 1500 ms limit is a threshold chosen for these functional runs. It is not a performance test or benchmark.

## Criteria
- **Entry:** API available; collection and environment imported.
- **Exit:** all test cases executed; failures analyzed and documented.

## Limitations
POST, PUT and DELETE are simulated and not persisted. Data and availability may change.

## Results
10 test cases: 8 passed, 2 failed. 30 assertions: 26 passed, 4 failed. The failures (TC-07, TC-09) are documented as observed limitations.

# Test Plan: DummyJSON Products API

## Objective
Verify that the products endpoints return the expected status codes and data for CRUD and negative scenarios.

## Scope
**In scope:** list, get by ID, non-existent ID, create, update and delete.

**Out of scope:** authentication, load and security testing, and other DummyJSON resources.

## Approach
Functional API testing in Postman. Each test case has three assertions: status code, response time below 1500 ms, and one check on the response content.

## Environment
- Base URL: `https://dummyjson.com` (variable `baseUrl`)
- Tool: Postman (Collection Runner)

## Entry and Exit Criteria
- **Entry:** API available; collection and environment imported.
- **Exit:** all 6 test cases executed and failures reported as bugs.

## Risks and Limitations
- DummyJSON is a public API, so availability and data may change.
- POST, PUT and DELETE are simulated and not persisted.

## Results
6 test cases executed, 18/18 assertions passed, no bugs found.

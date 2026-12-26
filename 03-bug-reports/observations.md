# Observed Limitations

These are not logged as confirmed bugs: DummyJSON is a mock API and no documented rule requires these validations.

| Test case | Input | Expected | Observed |
|---|---|---|---|
| TC-07 | Product without title | 400 with error message | 201, product returned without title |
| TC-09 | Price sent as text (`"abc"`) | 400 with error message | 201 Created |

In a real product API, both would be raised with the team as missing input validation.

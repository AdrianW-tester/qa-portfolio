# Test Plan: Restful-booker API

## 1. Scope
**In scope:** API testing in Postman of https://restful-booker.herokuapp.com:
- `/ping` (health check)
- `/auth` (token generation)
- `/booking` (GET list and filter, POST)
- `/booking/:id` (GET, PUT, PATCH, DELETE)

**Out of scope:** UI, performance and penetration testing.

**Note:** This is an educational project. The test cases are a representative
sample covering the main techniques and scenarios, not an exhaustive set.

## 2. Objectives
- Verify the API behaviour against the Swagger documentation
  (https://restful-booker.herokuapp.com/apidoc/index.html).
- Investigate the API behaviour for invalid input and missing authorization.
- Where the documentation is silent, expected results follow HTTP conventions
  and are marked as hypotheses.

## 3. Risks and Mitigation
| Risk | Mitigation |
|---|---|
| Public, shared API: other users may modify data during testing | Each test creates its own booking (Setup) and removes it afterwards (Cleanup); Setup and test are executed back to back |
| API may be temporarily unavailable or blocked by its owner | Check `/ping` before each session |
| Token expiry is not documented | Obtain a fresh token before test execution |
| Limited time and tester experience | Selective coverage based on risk and technique variety |

## 4. Entry Criteria
- Postman installed and configured (collection, environment)
- Access to the Swagger documentation
- API available (`/ping` responds)

## 5. Exit Criteria
- All planned test cases executed
- Deviations from expected results documented as observations
- Test report completed

## 6. Resources
- Postman
- Swagger documentation
- Web browser
- Word and Excel (working documents), VS Code (Markdown, Gherkin), GitHub (publication)

# Restful-booker API Testing

## Table of Contents
- [Project Overview](#project-overview)
- [Test Summary](#test-summary)
- [Scope of Testing](#scope-of-testing)
- [Testing Techniques](#testing-techniques)
- [Repository Structure](#repository-structure)
- [Test Artefacts](#test-artefacts)

## Project Overview
API testing of the public Restful-booker API (hotel booking service), covering the full tester workflow: test plan, test cases, Gherkin scenarios, execution in Postman and a test report.

**Status:** Work in progress (test execution in progress).

## Test Summary
To be completed after test execution.

## Scope of Testing
- Authentication (`/auth`)
- Booking management (`/booking`, `/booking/:id`): GET, POST, PUT, PATCH, DELETE
- Health check (`/ping`)
- Input validation and authorization (token, Basic Auth)

Out of scope: UI, performance and penetration testing.

## Testing Techniques
- Equivalence Partitioning (login credentials, booking ID, data types, date format, authorization)
- Boundary Value Analysis (totalprice: 0 and -1)
- Positive and negative testing
- Authorization testing
- Exploratory testing (expected results verified against actual API behaviour)

## Repository Structure
(to be completed)

## Test Artefacts
(to be completed)

# Level 3 Software Testing (7540-043) - City & Guilds

## Table of Contents
- [Project Overview](#project-overview)
- [Test Summary](#test-summary)
- [Scope of Testing](#scope-of-testing)
- [Testing Techniques](#testing-techniques)
- [Repository Structure](#repository-structure)
- [Test Artefacts](#test-artefacts)

---

## Project Overview

Manual testing of **QUOTE v2** - a motor insurance premium calculator
developed for a fictional call centre client (DirectQuote).

Testing was performed based on the official assignment specification
(7540-043 Assignment A) under the supervision of a Senior QA Engineer
acting as Team Lead.

Test cases and bug reports were initially managed in Jira and
subsequently migrated to Excel for portfolio purposes.

---

## Test Summary

| Total TC | Pass | Fail | Bugs Reported |
|----------|------|------|---------------|
| 41       | 13   | 28   | 17            |

---

## Scope of Testing

- **Premium calculation** - Annual and Monthly Premium rules including age, vehicle class, claim history and mileage discount
- **Input validation** - Date of Birth, Year First Registered, Valuation, Estimated Annual Mileage, Claims in Last 5 Years, Registration Number
- **File operations** - Save Quote, Open, Close, Print Quote, Exit
- **Output verification** - printed quote format and .txt file export
- **End-to-end scenarios** - full quote workflow from data entry to file export

---

## Testing Techniques

- Equivalence Partitioning
- Boundary Value Analysis
- Decision Table Testing
- End-to-End Testing
- Exploratory Testing

---

## Repository Structure

```
insurance-premium-calculator/
├── app/                          (QUOTE v2 - tested application)
├── docs/                         (assignment specification PDF)
├── test/
│   ├── TestLog_AssignmentA_AdrianWasko.xlsx
│   ├── Test_Data/                (input data files)
│   └── Attachments/              (screenshots and recordings per bug ID)
└── README.md
```

---

## Test Artefacts

| Artefact | Description |
|----------|-------------|
| [TestLog_AssignmentA_AdrianWasko.xlsx](test/TestLog_AssignmentA_AdrianWasko.xlsx) | Excel workbook containing: Test Cases, Bug Reports, Test Data (decision table), Retrospective (What Went Well / To Improve) |
| [Attachments](test/Attachments) | Screenshots and recordings per bug ID |
| [Test Data](test/Test_Data) | Input data used during testing |
| [Specification](docs/7540-043_Assignment_version_A_v1.pdf) | Original assignment and software specification |
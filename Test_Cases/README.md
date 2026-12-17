# LifeLink – Lab 6 Test Cases

This folder holds the unit and integration test cases for LifeLink – Blood Donor Coordination Platform.

| File | Contents |
|---|---|
| `Lab6_Unit_Test_Cases.xlsx` | 18 unit test cases (User Authentication UT-01 to UT-06, Blood Request Management UT-07 to UT-12, Donor Availability UT-13 to UT-18) and a summary sheet |
| `Lab6_Integration_Test_Cases.xlsx` | 16 integration test cases (IT-01 to IT-16), the bottom-up integration strategy, stubs and drivers, and the traceability matrix with test case IDs |

## Integration strategy
Bottom-up: repositories, then services, then controllers, then the user interface, with regression testing after each step.

## Status values
`Not run`, `Pass`, `Fail`, `Blocked`. All cases are currently **Not run**; Actual Result and Status are filled in when the tests are executed.

## References
Design references point to use cases, classes and sequence diagrams in `SDD v1.0` (`05-design-model`). Match the requirement names to the requirement IDs in `SRS v1.0`.

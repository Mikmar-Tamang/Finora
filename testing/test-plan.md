# Software Testing Plan: Finora

Testing covers Unit, Integration, System, and User Acceptance Testing (ISTQB, 2024). Because this assignment is a documentation simulation without a working application, all test statuses remain `Not Run`.

## Negative Scenarios Covered
- NT-01: Incorrect password -> Reject login
- NT-02: Banned account attempts login -> Deny access
- NT-03: Cashier manages employees -> Deny access
- NT-04: Unrelated user opens business -> Deny access
- NT-05: Negative product price -> Reject input
- NT-06: Bill without products -> Show validation message

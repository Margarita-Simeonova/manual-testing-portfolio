# Test Plan – Login Page

## 1. Introduction
This plan describes the scope, approach and criteria for manual testing of the login page of the Practice Test Automation website.

## 2. Application under test
- **URL:** https://practicetestautomation.com/practice-test-login/
- **Module:** login, log out and the success page
- **Test credentials:** student / Password123 (published on the page)

## 3. Objectives
- Verify login with valid credentials and correct redirection
- Verify login failure and error messages for invalid or empty input
- Verify basic security behaviour of the login flow
- Verify consistent behaviour across browsers and on a mobile viewport

## 4. Scope

**In scope**
- Valid and invalid login, empty fields, case sensitivity, extra spaces
- Error messages and how they update between attempts
- Log out, browser Back button, page refresh
- Basic security checks: password masking, SQL and script injection, access to the success page without login, Back after log out
- Compatibility: Chrome, Firefox, Edge; mobile viewport (375 px)
- Keyboard use: Enter key, Tab order

**Out of scope**
- Performance and load testing
- Penetration testing and server-side security
- Database validation
- Password reset and registration (not present on the page)

## 5. Approach
- Manual testing with techniques: positive, negative, boundary (empty input), equivalence classes (valid / invalid credentials), basic security checks
- 25 test cases in three groups: positive (TC-P), negative (TC-N), regression (TC-R)
- **Smoke set**, run first after every change: TC-P01, TC-P03, TC-N01, TC-N02
- Test cases are maintained in Qase and in [test-cases/login-test-cases.md](test-cases/login-test-cases.md)
- Each failed test gets a bug report in [bug-reports](bug-reports/)

## 6. Test environment
- Windows 11
- Chrome (main browser), Firefox and Edge for TC-R01
- Chrome DevTools: device mode (TC-R02), Console (TC-R06)
- Qase for test management, GitHub for documentation

## 7. Entry criteria
- The login page is accessible
- Test cases are reviewed and ready in Qase

## 8. Exit criteria
- All 25 test cases are executed (Pass / Fail / Blocked)
- Every failed test has a bug report
- Results are recorded in [test-execution](test-execution/)

## 9. Deliverables

| Deliverable | Location |
|---|---|
| Test plan | this file |
| Test cases | [test-cases/login-test-cases.md](test-cases/login-test-cases.md) |
| Test run results | [test-execution](test-execution/) |
| Bug reports | [bug-reports](bug-reports/) |

## 10. Risks

| Risk | Mitigation |
|---|---|
| The public site changes during testing | Record date and browser version in every run |
| It is a practice site, some behaviour may be intentional | Report it as in a real product and note it in the bug report |
| Browser updates during a run | Record the exact version shown at the time of testing |

## 11. Author
Margarita Simeonova

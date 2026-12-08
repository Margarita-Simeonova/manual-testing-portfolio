# Manual Testing Portfolio – Login Page

Manual testing of the login form on [Practice Test Automation](https://practicetestautomation.com/practice-test-login/): test design, test execution and bug reporting.

## What was tested

- Login with valid and invalid credentials
- Error messages for wrong username and wrong password
- Empty fields, case sensitivity, extra spaces
- Basic security checks (SQL injection, script injection, access without login)
- Log out, browser Back button, page refresh
- Cross-browser and mobile viewport (regression)

## Project structure
| Folder | Content |
|---|---|
| [test-plan.md](test-plan.md) | Scope, approach, environment, entry/exit criteria |
| [test-cases](test-cases/) | Test cases: positive, negative and regression suite |
| [test-execution](test-execution/) | Results of each test run (Pass / Fail / Blocked) |
| [bug-reports](bug-reports/) | One file per bug found |

## Summary of the latest run

Run of 2026-12-08 · Windows 11, Chrome 158 (cross-browser check also in Firefox and Edge)

| Test cases | Passed | Failed | Blocked | Bugs reported |
|---|---|---|---|---|
| 25 | 23 | 2 | 0 | 2 |

| Bug | Severity | Summary |
|---|---|---|
| [BUG-001](bug-reports/BUG-001-enter-key-does-not-submit-login-form.md) | Minor | Enter key does not submit the login form |
| [BUG-002](bug-reports/BUG-002-success-page-accessible-without-login.md) | Critical | Success page is accessible without logging in |

Full results: [test-run-2026-12-08.md](test-execution/test-run-2026-12-08.md)

## How I used AI

- **Test design:** I designed the test cases together with Claude (Anthropic): AI suggested edge cases and wording, I selected, adjusted and prioritized them.
- **Review:** Claude reviewed the test cases, test run and bug reports for gaps and inconsistencies.
- **Cross-check:** AI compared the run results with the open defects and pointed out a test marked Passed whose expected result did not match the page (TC-N12 → BUG-002). I re-ran it and confirmed the bug.
- **Wording:** AI helped make actual results and bug reports short and specific.

All tests were executed manually by me; every AI suggestion was checked before it was accepted.

## Tools

Qase (test management) · Chrome, Firefox, Edge · Chrome DevTools · GitHub · Markdown

## Author

Margarita Simeonova · [LinkedIn](https://www.linkedin.com/in/margarita-simeonova-27249778/)

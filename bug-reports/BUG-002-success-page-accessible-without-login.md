# BUG-002: Success page is accessible without logging in

| Field | Value |
|---|---|
| Severity | Critical |
| Priority | High |
| Status | Open |
| Environment | Windows 11, Chrome 158.0.8127.108, Incognito window |
| Found in | TC-N12 |
| Date | 2026-12-08 |
| Reproducibility | Always |

## Preconditions
User is not logged in. A new Incognito window is open.

## Steps to reproduce
1. Paste `https://practicetestautomation.com/logged-in-successfully/` into the address bar
2. Press **Enter**

## Expected result
The user is redirected to the login page and cannot see the success page.

## Actual result
No redirect. The success page is displayed with the text "Congratulations student. You successfully logged in!" and a Log out button, although no login was performed.

## Impact
Any page that should be visible only after login can be opened directly by URL. In a real application this exposes protected content to unauthenticated users.

## Attachments
<img width="1360" height="768" alt="image" src="https://github.com/user-attachments/assets/910378ac-9122-419e-a7ca-eee5ad673d28" />


## Notes
The page is served without any session check (no cookies are set). The login page itself works correctly (TC-N01, TC-N02 passed).

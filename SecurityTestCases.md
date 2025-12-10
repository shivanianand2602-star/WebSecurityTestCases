# Generic Web Security Test Cases

This repository contains generic web security test cases covering **XSS (Cross-Site Scripting), CSRF (Cross-Site Request Forgery), Cookies, Password Policies, HTTPS, and Session Management**.  
Tests are manually executed to validate input handling, session management, and sensitive data security.

---

## XSS (Cross-Site Scripting)

| ID | Test Case | Steps | Input | Expected Result | Actual Result | Status |
|----|-----------|-------|-------|----------------|---------------|--------|
| XSS-001 | Verify HTML/JS input in search box | Enter HTML tags in search box and submit | `<i>test</i>` | Should not execute HTML or JS | Partial Pass – blocked but raw input visible in source | Partial Pass |
| XSS-002 | Verify HTML/JS input in URL | Enter HTML tags in URL parameters | `<i>test</i>` | Should not execute HTML or JS | Fail – executed in some cases | Fail |
| XSS-003 | Verify source code encoding | View page source after entering HTML | `<i>test</i>` | Source should encode HTML entities | Fail – raw HTML visible | Fail |

*Notes:* Tests performed across multiple websites. Focus is on input sanitization, preventing HTML/JS execution, and ensuring proper encoding.

---

## CSRF (Cross-Site Request Forgery)

| ID | Test Case | Steps | Expected Result | Actual Result | Status |
|----|-----------|-------|----------------|---------------|--------|
| CSRF-001 | Sensitive data sent via POST | Submit forms containing confidential data | POST only | Fail – GET request contains confidential data | Fail |
| CSRF-002 | Password should not appear in URL | Reset password and check URL | Password not in URL | Fail – Password visible in URL | Fail |
| CSRF-003 | Hidden fields properly set | Inspect hidden fields in forms & requests | Values match expected | Pass | Pass |
| CSRF-004 | Hidden field matches CSRF token cookie | Compare hidden field & cookie values | Values identical/linked | Pass | Pass |
| CSRF-005 | Tampered hidden field fails | Modify hidden field and submit | Submission should fail | Fail – Submission succeeded | Fail |
| CSRF-006 | Session token from another system fails | Reuse token from another session | Submission should fail | Fail – Submission succeeded | Fail |
| CSRF-007 | Server-side validation enforced | Submit invalid input via proxy | Should trigger error | Fail – Submission succeeded | Fail |

---

## Cookies & Session Management

| ID | Test Case | Steps | Expected Result | Actual Result | Status |
|----|-----------|-------|----------------|---------------|--------|
| COOK-001 | Login cookies set as secure | Inspect cookies after login | Secure flag set | Pass | Pass |
| COOK-002 | Auth cookies over HTTPS | Inspect URL & cookie | HTTPS & secure | Pass | Pass |
| COOK-003 | Confidential cookies expire frequently | Inspect expiration | Frequent expiry | Pass | Pass |
| COOK-004 | Session expires on browser close | Login, close, reopen | User logged out | Pass | Pass |
| COOK-005 | Session cookies correct expiry | Inspect session cookie | Expiry = "session" | Pass | Pass |

---

## Password & Account Security

| ID | Test Case | Steps | Expected Result | Actual Result | Status |
|----|-----------|-------|----------------|---------------|--------|
| PASS-001 | Enforce strong passwords | Set password ignoring complexity rules | Show error message | Pass | Pass |
| PASS-002 | All password URLs use HTTPS | Inspect login, reset, forgot password | HTTPS | Pass | Pass |
| PASS-003 | Password not sent as cookie | Inspect network/cookies | Password not sent; secure if sent | Pass | Pass |
| PASS-004 | Credentials not via GET | Login & inspect request type | POST only | Pass | Pass |
| PASS-005 | Admin cannot view user passwords | Login as admin | Cannot access passwords | Pass | Pass |
| PASS-006 | Password not emailed | Register and check email | Password not received | Pass | Pass |
| PASS-007 | Account lockout on wrong password | Enter wrong password 5 times | Account locked | Fail | Fail |

---

## HTTPS & Data Security

| ID | Test Case | Steps | Expected Result | Actual Result | Status |
|----|-----------|-------|----------------|---------------|--------|
| SEC-001 | All internal pages use HTTPS | Inspect network requests | HTTPS links | Pass | Pass |

---

### Notes

- **Pass / Partial Pass / Fail** indicates actual outcome vs expected result.  
- Dummy credentials (`test@123.com`) used for examples.  
- Tests focus on manual validation of web application security.  
- Can be extended with automated scripts in the future.  

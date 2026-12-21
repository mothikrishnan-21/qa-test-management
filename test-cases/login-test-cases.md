# Login Test Cases

| Test ID | Scenario | Steps | Expected result |
|---|---|---|---|
| TC-LOGIN-001 | Valid credentials | Enter a registered email and correct password; select Login. | User is logged in and redirected to the dashboard. |
| TC-LOGIN-002 | Invalid password | Enter a registered email and incorrect password. | A clear validation message is displayed; access is denied. |
| TC-LOGIN-003 | Empty fields | Leave email and password blank; select Login. | Required-field messages are displayed. |
| TC-LOGIN-004 | Invalid email format | Enter an incorrectly formatted email address. | Email format validation is displayed. |
| TC-LOGIN-005 | Password masking | Type a password in the password field. | Password characters are masked by default. |

## Notes

These are sample test cases for learning and demonstration. They are not results from testing a real application.

# Login test cases

| | |
|---|---|
| Application under test | https://the-internet.herokuapp.com/login (public practice site by Sauce Labs) |
| Written | November 20, 2026 |
| Last checked | December 12, 2026 |
| Valid credentials on this page | user `tomsmith`, password `SuperSecretPassword!` |

| ID | What I test | Steps | Expected result | Result | Status |
|---|---|---|---|---|---|
| TC-01 | Login with a valid user and password | 1. Open the login page. 2. Type `tomsmith` in Username. 3. Type `SuperSecretPassword!` in Password. 4. Click Login. | Browser goes to `/secure` and shows "You logged into a secure area!" | Went to `/secure`, message shown | Pass |
| TC-02 | Login with a valid user and a wrong password | 1. Open the login page. 2. Type `tomsmith` in Username. 3. Type `wrong` in Password. 4. Click Login. | Stays on the login page and shows "Your password is invalid!" | Stayed on `/login`, message shown | Pass |
| TC-03 | Login with a user that does not exist | 1. Open the login page. 2. Type `nope` in Username. 3. Type `SuperSecretPassword!` in Password. 4. Click Login. | Stays on the login page and shows "Your username is invalid!" | Stayed on `/login`, message shown | Pass |
| TC-04 | Login with both fields wrong | 1. Open the login page. 2. Type `nope` in Username. 3. Type `nope` in Password. 4. Click Login. | Stays on the login page and shows "Your username is invalid!" | Stayed on `/login`, showed "Your username is invalid!" only | Pass |
| TC-05 | Login with both fields empty | 1. Open the login page. 2. Leave Username and Password empty. 3. Click Login. | Stays on the login page and shows "Your username is invalid!" | Stayed on `/login`, message shown | Pass |

## Notes

- Each case changes one thing from the valid login, so a failure points at one cause.
- TC-04 shows the username message only. The page checks the username before the password, so a wrong password is not reported when the username is also wrong.
- TC-05 shows the same message as TC-03. The page does not have a separate "field required" message.

## Template

Copy the table for a new set of cases. Columns: ID, what I test, steps, expected result, result, status. One row per case, one thing tested per row.

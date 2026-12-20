Login Page – Test Cases

Project: Web Application
Module: Login
Tester: QA Engineer

TC-001 – Login with valid credentials

Preconditions: User has a registered account.

Steps:

1. Open the login page.
2. Enter a valid email.
3. Enter a valid password.
4. Click the Login button.

Expected Result: The user successfully logs in and is redirected to the home page.

TC-002 – Login with invalid password

Steps:

1. Open the login page.
2. Enter a valid email.
3. Enter an invalid password.
4. Click the Login button.

Expected Result: An error message is displayed. The user cannot log in.

TC-003 – Login with empty fields

Steps:

1. Open the login page.
2. Leave the email and password fields empty.
3. Click the Login button.

Expected Result: Validation messages are displayed.

TC-004 – Login with invalid email format

Steps:

1. Open the login page.
2. Enter an invalid email format.
3. Enter a password.
4. Click the Login button.

Expected Result: The application displays an email validation message.

TC-005 – Password visibility

Steps:

1. Open the login page.
2. Enter a password.
3. Click the password visibility icon.

Expected Result: The password becomes visible.

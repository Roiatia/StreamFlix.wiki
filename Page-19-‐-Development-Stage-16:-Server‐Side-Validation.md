
## What Was Done

Server-side validation was added to the login flow.

The server validates:

- Empty email.
- Invalid email format.
- Empty password.
- Password shorter than 6 characters.
- Incorrect email or password.

## Why Server-Side Validation Was Needed

Client-side validation improves user experience, but it is not enough for security.

A user can bypass client-side validation by:

- Disabling JavaScript.
- Editing the HTML.
- Sending manual requests.
- Using browser developer tools.

Server-side validation ensures that invalid data is rejected even if the frontend is bypassed.

## Why the Same Rules Exist on Client and Server

The client and server both check similar rules.

This gives two benefits:

- The user gets fast feedback in the browser.
- The server still enforces the rules securely.

## Why Errors Are Returned Through Query Parameters

When validation fails, the server redirects back to the login page with an error in the URL.

Example:

    /?emailError=Please%20enter%20a%20valid%20email%20address

The frontend reads the query parameter and displays the error message in the form.

This approach was used because it is simple and works well with regular HTML form submission.

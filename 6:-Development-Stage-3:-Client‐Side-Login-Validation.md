```md

# Stage 3 - Client-Side Login Validation

## What Was Done

Client-side validation was added to improve the login form experience.

The validation checks:

- Email is not empty.
- Email has a valid format.
- Password is not empty.
- Password has at least 6 characters.

## Main File

```text
js/login.js
```

## Why Client-Side Validation Was Used

Client-side validation gives immediate feedback to the user before the form is submitted.

This improves user experience because the user does not need to wait for a server response to know that something is wrong.

## Validation Structure

The code uses a regular expression to check the email format:

```js
const EMAIL_RE = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
```

This pattern checks for a basic email structure:

```text
something@something.something
```

## Why Helper Functions Were Used

The login validation uses helper functions such as:

```js
showError()
clearError()
validate()
```

This makes the code cleaner and avoids repeating the same logic multiple times.

### `showError()`

Used to display an error message and visually mark the input as invalid.

### `clearError()`

Used to remove the error message and reset the input style.

### `validate()`

Used to check all form fields before allowing submission.

## Why Errors Clear While Typing

The project clears field errors when the user starts typing again.

This was done because it creates a smoother user experience.  
Once the user tries to fix the mistake, the interface immediately responds instead of keeping old error messages visible.
```
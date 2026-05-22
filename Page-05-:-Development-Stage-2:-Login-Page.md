
# Stage 2 - Login Page

## What Was Done

The login page was created as the entry point of the application.

The page includes:

- StreamFlix logo.
- Email input.
- Password input.
- Login button.
- "Try with code" button.
- Remember me checkbox.
- Forgot password link.
- Signup text.
- Educational disclaimer.

## Main File

```text
index.html
```

## Styling File

```text
css/LoginPage.css
```

## Why a Separate Login Page Was Used

A streaming service usually starts with authentication before the user can access profiles or content.  
Creating a dedicated login page made the user flow more realistic:

```text
Login → Profile Selection → Main Dashboard
```

## Why the Page Uses a Dark Theme

The dark theme was chosen because it matches the visual style of modern streaming platforms.  
It also makes content thumbnails and red action buttons stand out more clearly.

## Why Bootstrap Was Used on the Login Page

Bootstrap helped create a clean and responsive form quickly.

Examples:

- `form-control` for inputs.
- `btn` for buttons.
- `w-100` for full-width buttons.
- `d-flex` for layout alignment.

Custom CSS was added on top of Bootstrap to make the page look more like StreamFlix instead of a default Bootstrap form.
```

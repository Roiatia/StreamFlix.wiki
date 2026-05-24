
## API Routes

The project includes backend routes for login, logout, personas, and content.

## Public Routes

### `GET /`

Loads the login page.

### `POST /login`

Receives the login form submission.

The server validates:

- Email is required.
- Email format is valid.
- Password is required.
- Password length is at least 6 characters.
- Credentials match the expected login.

If login succeeds, the server creates a session cookie.

### `GET /logout`

Logs the user out by removing the session token and clearing the cookie.

## Protected Page Routes

### `GET /UserScreen.html`

Loads the profile selection screen.  
Requires a valid session cookie.

### `GET /interface.html`

Loads the main dashboard.  
Requires a valid session cookie.

## Protected API Routes

### `GET /api/personas`

Returns the list of available profiles.

### `POST /api/personas`

Creates a new profile in memory.

Validation rules:

- Name is required.
- Name must be 30 characters or fewer.
- Name must not already exist.

### `GET /api/content?persona=<id>`

Returns content for the selected persona.

If the persona does not exist, the server returns an error.  
If a new persona has no assigned content, the server falls back to guest content.

## Why API Routes Were Added

API routes make the project cleaner because the frontend requests data instead of storing everything directly in JavaScript.

They also allow the server to protect data and return only the content relevant to the selected profile.

## What Was Done

A basic session system was added using cookies.

When login succeeds:

1. The server creates a random session token.
2. The token is saved in memory using a `Set`.
3. The token is sent to the browser as an `httpOnly` cookie.
4. The user is redirected to the profile selection page.

## Protected Pages

The following pages are protected:

```text
/UserScreen.html
/interface.html
```

## Protected API Routes

The API routes are also protected:

```text
/api/personas
/api/content
```

This means users cannot request profile or content data unless they are logged in.

## Why This Matters

Earlier frontend-only versions could not truly protect internal pages.

The Express server now checks the session cookie before allowing access to protected pages or API data.

## Logout

When the user logs out:

- The session token is removed from the server's memory.
- The cookie is cleared.
- The user is redirected to the login page.
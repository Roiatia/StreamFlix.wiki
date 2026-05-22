## What Was Done

A basic authentication session system was added.

When the user logs in successfully:

1. The server creates a random session token.
2. The token is saved in memory on the server.
3. The token is sent to the browser as a cookie.
4. The user is redirected to the profile selection page.

## Session Store

The project uses a `Set` to store active sessions:

    const sessions = new Set();

A `Set` was used because it stores unique values and provides simple lookup.

## Session Token

The session token is generated using Node's `crypto` module:

    const token = crypto.randomBytes(32).toString('hex');

This creates a random value that is difficult to guess.

## Cookie

The token is saved in a cookie:

    res.cookie('session', token, { httpOnly: true });

The cookie allows the browser to send the session token back to the server on future requests.

## Why Cookies Were Used

HTTP is stateless. Each request is separate.

Cookies allow the app to remember that the user already logged in.

## Why `httpOnly` Was Used

The cookie is marked as `httpOnly`.

This means browser JavaScript cannot directly read the cookie.

This is a basic security improvement because it reduces the chance of client-side scripts stealing the session token.

## Protected Routes

The following pages are protected:

- `/UserScreen.html`
- `/interface.html`

If the user is not logged in, the server redirects them back to the login page.

## Why Protected Routes Were Needed

Without protected routes, a user could open internal pages directly by typing their URL.

Protected routes ensure that the user must log in before accessing the profile screen or dashboard.

## Logout

Logout removes the token from the server session store and clears the cookie.

This ends the authenticated session.

## What Was Done

A backend server was added using Node.js and Express.

## Main File

- `server.js`

## Main Responsibilities

The server handles:

- Serving static files.
- Showing the login page.
- Receiving login form submissions.
- Validating login data.
- Creating sessions.
- Protecting internal pages.
- Logging users out.

## Why Express Was Added

Before this stage, the project was mainly a frontend application.

Adding Express allowed the project to support real server-side behavior, such as processing login requests and protecting pages.

## Why `express.static()` Was Used

The project includes many static files:

- HTML files.
- CSS files.
- JavaScript files.
- Images.

`express.static()` allows Express to serve these files to the browser.

## Why `express.urlencoded()` Was Used

The login form sends data using a normal form POST request.

The server uses:

    app.use(express.urlencoded({ extended: false }));

This allows Express to read form fields from `req.body`.

Without this middleware, the server would not easily access:

- `req.body.email`
- `req.body.password`

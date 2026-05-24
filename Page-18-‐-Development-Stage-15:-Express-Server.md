
## What Was Done

A backend server was added using Node.js and Express.

## Main File

- `server.js`

## Main Responsibilities

The server handles:

- Serving the login page.
- Serving protected pages.
- Serving selected static folders.
- Login validation.
- Session creation.
- Logout.
- Loading JSON data.
- Returning personas through API routes.
- Returning persona-specific content through API routes.
- Creating new profiles in memory.

## Static Folders

The server exposes only specific static folders:

```js
app.use('/css', express.static('css'));
app.use('/js', express.static('js'));
app.use('/images', express.static('images'));
app.use('/content-images', express.static('content-images'));
```

## Why Static Access Was Limited

The server does not expose the whole project folder anymore.

This is better because internal files such as the `data` folder are not directly available from the browser.

Instead, data is returned only through protected API routes.

## API Routes

The server includes these protected API routes:

```text
GET /api/personas
POST /api/personas
GET /api/content?persona=<id>
```

These routes allow the frontend to load profiles, create new profiles, and request content for the selected persona.

## Separation of Data and Logic

The project was simplified by moving data into JSON files.

Instead of keeping all content and profiles inside JavaScript or HTML, the project now uses:

- `data/content.json`
- `data/personas.json`

This makes the frontend code smaller and easier to understand.

## Why JSON Files Were Used

JSON is a good choice for simple structured data.

It is readable, easy to edit, and works naturally with JavaScript and Node.js.

## Why API Routes Were Added

The frontend no longer reads data directly from static files.

Instead, it requests data from the server.

This gives the server control over:

- Which profiles are returned.
- Which content belongs to each persona.
- Whether the user is authenticated.
- Whether a new profile name is valid.

## Why `profiles.js` Was Added

`profiles.js` handles the profile screen logic.

It is responsible for:

- Fetching personas.
- Creating profile cards.
- Opening the Add Profile modal.
- Sending new profile data to the server.
- Displaying validation errors.

This keeps profile logic separate from content rendering logic.

## Why Content Is Filtered on the Server

The server filters content by persona before returning it to the frontend.

This keeps the dashboard simpler because it only receives the content it needs to display.
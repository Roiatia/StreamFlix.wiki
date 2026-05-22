## Separation of Responsibilities

The project separates the code by responsibility:

- HTML handles structure.
- CSS handles visual design.
- JavaScript handles frontend behavior.
- Express handles backend routing and authentication.

This separation makes the project easier to understand, debug, and maintain.

## Why Multiple JavaScript Files Were Used

The JavaScript code is split into several files:

- `login.js`
- `content.js`
- `nav.js`
- `search.js`

This avoids one large JavaScript file and makes each file responsible for a specific part of the app.

## Why Content Is Stored in JavaScript

The content catalog is stored as a JavaScript array because the project does not use a database.

This was appropriate because:

- The catalog is limited.
- The project is educational.
- The data can be filtered directly in the browser.
- It keeps the project simple.

## Why Helper Functions Were Used

Helper functions were used to avoid duplicated code.

Examples:

- `escapeHtml()`
- `renderCard()`
- `renderRow()`
- `getPersonaState()`
- `savePersonaState()`

This makes the code easier to update.

For example, if the card design changes, the developer can update `renderCard()` instead of editing many different HTML sections.

## Why `escapeHtml()` Was Added

The `escapeHtml()` function helps prevent unsafe HTML from being inserted into the page.

This is important when rendering dynamic content.

Even though the current content is controlled by the project, escaping values is a good security habit.

## Why In-Memory Sessions Were Used

The backend stores sessions in memory using a `Set`.

This is simple and suitable for a local educational project.

For a production application, a database or external session store would be better because in-memory sessions disappear when the server restarts.
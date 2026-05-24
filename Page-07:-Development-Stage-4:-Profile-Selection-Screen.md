
## What Was Done

A profile selection screen was added after login.

The screen asks:

```text
Who's Watching?
```

It allows the user to select an existing profile or add a new one.

## Main Files

- `UserScreen.html`
- `css/users.css`
- `js/profiles.js`
- `data/personas.json`

## How Profiles Work Now

In the simplified version, profiles are no longer written manually inside `UserScreen.html`.

Instead, the page loads profiles from the server:

```text
GET /api/personas
```

Then `js/profiles.js` creates the profile cards dynamically in the browser.

## Why This Is Better

This structure is cleaner because the HTML page only contains the container for the profiles.  
The actual profile data is stored separately in `data/personas.json`.

This makes it easier to add, remove, or change profiles without editing the HTML layout.

## Add Profile Feature

The Add Profile button now opens a Bootstrap modal.

The user can enter a new profile name, and the frontend sends it to the server:

```text
POST /api/personas
```

The server validates the name, creates a new persona object, stores it in memory, and returns it to the frontend.  
The frontend then adds the new profile card to the screen immediately.

## Why Query Parameters Are Still Used

When a user selects a profile, the selected persona is passed to the dashboard through the URL:

```text
interface.html?persona=roi
```

The dashboard reads this value and uses it to request the correct content and localStorage state.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Builds the page structure |
| CSS3 | Handles custom styling, dark theme, layout, hover effects, and animations |
| Bootstrap 5.3 | Provides responsive layout utilities, buttons, forms, modal behavior, and spacing helpers |
| JavaScript ES6+ | Handles validation, dynamic rendering, search, navigation, and user actions |
| Fetch API | Loads personas and content from backend API routes |
| localStorage | Saves per-profile actions such as watched titles, liked titles, and My List |
| JSON | Stores content and persona data outside the frontend logic |
| Node.js | Runs the backend server |
| Express | Handles routes, static assets, login, APIs, and protected pages |
| Cookies | Stores the session token in the browser |
| Crypto | Generates secure random session tokens |

## Why JSON Was Added

The project now stores content and persona data inside JSON files instead of hardcoding everything in JavaScript or HTML.

This was done to simplify the code and separate data from behavior.

For example:

- `data/content.json` stores movies, shows, games, popular IDs, and like counts.
- `data/personas.json` stores the default profiles.

## Why Fetch API Was Used

The frontend now requests data from the server using `fetch`.

This allows the dashboard to load only the content that belongs to the selected profile.

Example:

```text
/api/content?persona=roi
```

This makes the frontend more flexible and closer to how real web applications work.
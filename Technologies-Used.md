# Page 3 - Technologies Used

# StreamFlix - Technologies Used

## HTML5

HTML5 was used to create the structure of the application pages.

It defines:

- The login form.
- The profile cards.
- The navigation bar.
- The main content area.
- Buttons, links, images, and layout containers.

HTML was chosen because it is the foundation of web pages and is required for building semantic, browser-readable page structure.

## CSS3

CSS3 was used to style the application and create the visual identity of StreamFlix.

It controls:

- Dark theme colors.
- Layout spacing.
- Fonts.
- Hover effects.
- Cards.
- Profile screens.
- Search styling.
- Carousel buttons.
- Like button animations.

CSS was used because the project needed custom styling beyond the default Bootstrap look.  
The Netflix-inspired interface required a dark theme, red accent color, content cards, hover animations, and custom dashboard layout.

## Bootstrap 5.3

Bootstrap was used to simplify responsive layout and common UI behavior.

It helped with:

- Form styling.
- Buttons.
- Flex layouts.
- Spacing utilities.
- Responsive page structure.
- Faster UI development.

Bootstrap was chosen because it provides ready-made utility classes and consistent responsive behavior.  
Instead of writing every layout rule manually, Bootstrap allowed the project to use classes like `d-flex`, `align-items-center`, `w-100`, `btn`, and `form-control`.

Custom CSS was still used because the project needed a unique streaming-platform style.

## JavaScript ES6+

JavaScript was used for the dynamic and interactive parts of the project.

It handles:

- Login validation.
- Rendering content cards.
- Switching categories.
- Searching and filtering.
- Like buttons.
- Watch state.
- My List.
- Personalized recommendations.
- Profile-specific state.

JavaScript was chosen because the project needed client-side behavior without reloading the page for every interaction.

## localStorage

`localStorage` was used to store user-specific data inside the browser.

It stores:

- Watched content IDs.
- Liked content IDs.
- My List content IDs.

`localStorage` was used because it is simple, built into the browser, and does not require a database.  
For this project, it was a good fit because the data is small and personal to the current browser.

## Node.js

Node.js was used to run JavaScript on the server side.

It allows the project to:

- Start a local server.
- Handle login requests.
- Serve static files.
- Protect internal pages.

Node.js was chosen because the project already uses JavaScript on the frontend, so using JavaScript on the backend keeps the technology stack consistent.

## Express

Express was used as the backend web framework.

It handles:

- Routes.
- Static file serving.
- Login POST requests.
- Redirects.
- Protected routes.
- Logout.

Express was chosen because it is lightweight, simple, and commonly used with Node.js for small web applications.

## Cookies

Cookies were used to remember that a user is logged in.

The server creates a session token and sends it to the browser as a cookie.  
On future requests, the browser sends the cookie back to the server.

Cookies were chosen because they are the standard way to maintain login state between HTTP requests.

## Crypto

The Node.js `crypto` module was used to generate random session tokens.

This is better than using predictable values because session tokens should be difficult to guess.

```js
const token = crypto.randomBytes(32).toString('hex');
```

This creates a strong random token that can be stored in the server's session list.
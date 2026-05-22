```md

# Stage 9 - Navigation System

## What Was Done

A navigation system was added to switch between different dashboard categories.

## Main File

```text
js/nav.js
```

## Main Functions

```js
setActiveNav()
renderCategory()
setPageContent()
renderTVShows()
renderMovies()
renderGames()
renderNewAndPopular()
renderMyList()
renderByLanguage()
```

## Why Navigation Was Handled in JavaScript

The dashboard does not reload the page when switching categories.  
Instead, JavaScript updates the content area.

This makes navigation faster and smoother.

## Why a `switch` Statement Was Used

The `renderCategory()` function uses a `switch` statement to decide which render function should run.

This is useful because each navigation category has different rendering logic.

Example:

```text
tvshows → renderTVShows()
movies → renderMovies()
games → renderGames()
mylist → renderMyList()
```

## Why Categories Are Rendered From the Same Data

All categories use the same `streamflixContent` array.  
This avoids data duplication.

For example:

- The Movies page filters content where `type === "Movie"`.
- The TV Shows page filters content where `type === "TV Show"`.
- The Games page filters content where `type === "Game"`.

This keeps the data centralized and consistent.
```

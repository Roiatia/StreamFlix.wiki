```md

# Stage 10 - Search System

## What Was Done

A search system was added to the dashboard.

The search can find content by:

- Title
- Genre
- Type
- Description
- Year

## Main File

```text
js/search.js
```

## Main Functions

```js
toggleSearch()
closeSearch()
handleSearch()
renderSearchResults()
```

## Why Search Was Added

Search is an essential feature in a streaming platform.  
Users need a fast way to find a specific title, genre, or type of content.

## Why Live Search Was Used

The search updates as the user types.  
This creates a faster and more interactive experience.

The user does not need to press a search button.

## Why Search Uses an Overlay Outside the Home Feed

When the user is outside the Home tab, search results are shown in a dedicated overlay.  
This makes the results easier to focus on and separates them from the current category page.

## Why Home Search Works Differently

On the Home page, the search filters the existing feed directly.

This was done because the Home page already contains several rows of content, so filtering the feed feels natural there.

## Why `Escape` Closes the Search

Keyboard support improves usability.  
Pressing Escape is a common pattern for closing overlays, modals, and search interfaces.
```


```md

# Stage 7 - Dynamic Rendering

## What Was Done

The project uses JavaScript to dynamically generate content cards and rows.

Instead of hardcoding every movie or show in HTML, the app creates the UI from the content catalog.

## Main Functions

```js
renderCard()
renderTrendingCard()
renderRow()
renderHomeContent()
```

## Why Dynamic Rendering Was Used

Dynamic rendering makes the project easier to update.

If a new movie is added to the catalog, the developer only needs to add a new object to the array.  
The UI can then automatically display it in the correct category.

## Why Template Strings Were Used

The rendering functions use JavaScript template strings to generate HTML.

Example:

```js
return `
  <div class="content-card">
    ...
  </div>
`;
```

Template strings make it easier to build HTML blocks that include dynamic values such as title, image, year, and rating.

## Why Reusable Render Functions Were Created

Reusable functions prevent duplicated code.

For example, the same card structure is used in:

- Home page rows.
- Search results.
- My List.
- Category pages.

Using functions like `renderCard()` ensures that cards look and behave consistently across the app.
```
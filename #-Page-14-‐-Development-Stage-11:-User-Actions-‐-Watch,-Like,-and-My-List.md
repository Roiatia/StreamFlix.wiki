```md

# Stage 11 - Watch, Like, and My List

## What Was Done

Interactive user actions were added to each content card.

Users can:

- Mark a title as watched.
- Like or unlike a title.
- Add or remove a title from My List.

## Main Features

### Watch

The Watch button changes to Watched after clicking.

This allows the app to know what the user has already watched.

### Like

The Like button changes visual state and updates the displayed like count.

The project includes base like counts and adds one more like if the current user liked the title.

### My List

The user can save titles to a personal list.  
Saved titles appear under the My List category.

## Why These Features Were Added

These features make the app feel more like a real streaming service.

They also create user data that can be used for personalization.

## Why Button States Are Updated Dynamically

When the user clicks Like, Watch, or My List, the UI updates immediately.

This gives instant feedback and makes the interface feel responsive.

## Why Data Attributes Were Used

The code uses attributes such as:

```html
data-watch-id
data-like-id
data-list-id
```

These attributes connect buttons to specific content IDs.

This makes it easier to find and update all buttons related to the same content item.
```

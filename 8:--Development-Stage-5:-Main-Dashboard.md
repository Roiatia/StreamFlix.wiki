```md

# Stage 5 - Main Dashboard

## What Was Done

The main dashboard was created as the core screen of the application.

It includes:

- Fixed top navigation bar.
- StreamFlix logo.
- Category navigation.
- Search bar.
- Notification icon.
- Profile avatar.
- Logout link.
- Main content area.

## Main File

```text
interface.html
```

## Styling File

```text
css/interface.css
```

## Why a Fixed Navbar Was Used

The navbar is fixed at the top of the page so users can access navigation and search at all times.

This is useful in content-heavy applications because users may scroll through many rows of movies and shows.

## Why Categories Were Added

The dashboard includes categories such as:

- Home
- TV Shows
- Movies
- Games
- New & Popular
- My List
- Browse by Languages

These categories make the application feel closer to a real streaming platform.  
They also provide different ways to explore the same content catalog.

## Why the Content Area Is Dynamic

Instead of creating a separate HTML page for every category, JavaScript changes the content inside the dashboard.

This makes the app more efficient and easier to maintain.

For example:

```text
Click Movies → JavaScript renders movie rows
Click My List → JavaScript renders saved titles
Click Games → JavaScript renders games
```
```

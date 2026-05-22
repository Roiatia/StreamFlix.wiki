## What Was Done

Personalized recommendation rows were added to the Home page.

The app can show:

- Continue Watching.
- Because you watched...
- My List.
- Default genre rows.

## How Recommendations Work

The app checks the current profile's watched titles.

Then it finds other titles with matching genres.

Example:

    If the user watched a sci-fi title,
    the app recommends more sci-fi titles.

## Why Recommendations Were Added

Recommendations make the application feel more intelligent and realistic.

Real streaming platforms usually adapt the home screen based on user behavior.

## Why Genre-Based Recommendations Were Used

Genre-based recommendations are simple but effective.

They do not require machine learning, a server database, or complex algorithms.

The app can create personalized rows using only:

- The content catalog.
- The user's watched IDs.
- The genre field.

## Why a Fallback Feed Was Added

If the user has not watched anything yet, the app displays general rows such as:

- Trending Now
- Popular on StreamFlix
- TV Shows
- Movies
- Thriller & Crime
- Sci-Fi & Fantasy

This prevents the Home page from feeling empty for new users.

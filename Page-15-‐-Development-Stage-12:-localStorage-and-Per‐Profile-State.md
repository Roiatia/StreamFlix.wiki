
## What Was Done

The project saves user actions separately for each profile using `localStorage`.

Each profile stores:

- Watched titles.
- Liked titles.
- My List titles.

## State Structure

```js
{
  watchedIds: [],
  likedIds: [],
  myListIds: []
}
```

## What localStorage Stores

`localStorage` stores user activity only.

It does not store the full content catalog or the full profile list.

The content and profiles come from the backend API:

- `/api/content`
- `/api/personas`

## Why This Split Was Used

This keeps responsibilities clear:

- The server provides base data.
- The browser saves personal user activity.

This is a simple and effective structure for the project because user actions remain saved after refresh, while the main content data stays organized in JSON files.
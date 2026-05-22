
## What Was Done

The project saves each profile's activity separately using `localStorage`.

Each profile stores:

- Watched titles.
- Liked titles.
- My List titles.

## State Structure

    {
      watchedIds: [],
      likedIds: [],
      myListIds: []
    }

## Why localStorage Was Used

`localStorage` allows the browser to save data even after the page refreshes.

It was a good choice for this project because:

- The stored data is small.
- No database was required.
- It works directly in the browser.
- It is simple to use with JavaScript.

## Why Each Profile Has a Separate Storage Key

Each profile uses a different storage key.

Examples:

- `streamflix_persona_roi`
- `streamflix_persona_dan`
- `streamflix_persona_guest`

This prevents one user's data from affecting another user's data.

For example, Roi can like a movie without that movie appearing liked for Dan.

## Why IDs Are Stored Instead of Full Objects

The app stores only content IDs, not full content objects.

This is better because:

- It saves storage space.
- It avoids duplicating catalog data.
- If the title data changes later, the saved ID still points to the updated item.

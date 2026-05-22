```md


# Stage 4 - Profile Selection Screen

## What Was Done

A profile selection screen was added after login.

This screen asks:

```text
Who's Watching?
```

It includes multiple profiles:

- Roi
- Dan
- Guest
- Add Profile

## Main File

```text
UserScreen.html
```

## Styling File

```text
css/users.css
```

## Why a Profile Selection Screen Was Added

Streaming platforms commonly support multiple users under the same account.  
Adding profiles allowed the project to simulate a more realistic streaming experience.

It also made it possible to later add personalized data for each user.

## Why Profile Links Use Query Parameters

Each profile link sends the selected persona to the main dashboard using a URL query parameter.

Example:

```text
interface.html?persona=roi
```

This approach was used because it is simple and does not require a database or backend user system.

The main dashboard can read the selected profile from the URL and load the correct profile state.

## Why Avatar Cards Were Used

Avatar cards make the selection screen visual and familiar.  
They are easy to understand and match the experience users expect from streaming services.
```
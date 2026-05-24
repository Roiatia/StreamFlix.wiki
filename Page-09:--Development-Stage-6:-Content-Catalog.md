
## What Was Done

A content catalog was created for movies, TV shows, and games.

In the simplified version, the catalog is stored in:

```text
data/content.json
```

## Main Files

- `data/content.json`
- `js/content.js`
- `server.js`

## Content Object Structure

Each content item includes:

- `id`
- `title`
- `type`
- `genre`
- `year`
- `rating`
- `language`
- `description`
- `img`
- `personas`

Example:

```json
{
  "id": 1,
  "title": "Stranger Things",
  "type": "TV Show",
  "genre": "sci-fi",
  "year": 2016,
  "rating": "TV-14",
  "language": "English",
  "description": "A group of kids uncover supernatural mysteries in their small town.",
  "img": "/content-images/StrangerThings.png",
  "personas": ["roi", "dan", "guest"]
}
```

## Why the Catalog Was Moved to JSON

The catalog was moved out of JavaScript to simplify the frontend code.

This creates a cleaner separation:

- JSON stores the data.
- JavaScript renders the UI.
- Express controls which data is returned.

## Persona-Based Content

Each content item has a `personas` array.

This allows the server to return only the titles that belong to the selected profile.

Example:

```text
/api/content?persona=roi
```

This makes the dashboard feel more personalized.
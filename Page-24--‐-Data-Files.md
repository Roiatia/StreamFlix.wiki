

## Data Files

The project uses JSON files to store structured data.

## Main Files

```text
data/content.json
data/personas.json
```

## `personas.json`

This file stores the default profiles.

Each persona includes:

- `id`
- `name`
- `avatar`

Example:

```json
{
  "id": "roi",
  "name": "Roi",
  "avatar": "https://upload.wikimedia.org/wikipedia/commons/0/0b/Netflix-avatar.png"
}
```

## `content.json`

This file stores the streaming catalog.

It includes:

- `items`
- `popularIds`
- `baseLikeCounts`

Each content item includes metadata such as title, type, genre, year, rating, language, description, image, and assigned personas.

## Why Data Was Moved to JSON

Moving data to JSON simplified the code.

It also made the project easier to explain:

- JSON stores data.
- JavaScript renders UI.
- Express provides protected access to the data.

## Why `/data` Is Not Public

The server does not expose the `data` folder as a static folder.

This means users cannot directly open:

```text
/data/content.json
/data/personas.json
```

Instead, the frontend must request data through protected API routes.

This is a cleaner and safer structure.
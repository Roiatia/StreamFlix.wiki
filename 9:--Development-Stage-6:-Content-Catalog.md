```md

# Stage 6 - Content Catalog

## What Was Done

A content catalog was created in JavaScript.

Each content item includes:

- ID
- Title
- Type
- Genre
- Year
- Rating
- Language
- Description
- Image path

## Main File

```text
js/content.js
```

## Example Data Structure

```js
{
  id: 1,
  title: "Stranger Things",
  type: "TV Show",
  genre: "sci-fi",
  year: 2016,
  rating: "TV-14",
  language: "English",
  description: "A group of kids uncover supernatural mysteries in their small town.",
  img: "../content-images/StrangerThings.png"
}
```

## Why an Array of Objects Was Used

An array of objects was used because each title has multiple properties.  
This structure makes it easy to filter, sort, search, and render content.

For example:

- Filter by type.
- Filter by genre.
- Search by title.
- Group by language.
- Display title metadata.
- Load the correct image.

## Why Each Item Has an `id`

Each content item has a unique `id`.

The ID is used for:

- Tracking watched titles.
- Tracking liked titles.
- Saving titles to My List.
- Updating buttons for the correct content item.

Using IDs is better than using titles because titles can change or contain spaces and special characters.
```
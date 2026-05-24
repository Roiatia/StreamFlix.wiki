
## Manual Testing

This page documents the main manual tests performed on the StreamFlix project.

| Test | Expected Result |
|---|---|
| Open `/` | Login page loads |
| Submit empty login form | Validation errors appear |
| Submit invalid email | Email error appears |
| Submit short password | Password error appears |
| Submit wrong credentials | General login error appears |
| Submit correct credentials | User is redirected to profile selection |
| Open `/UserScreen.html` without login | User is redirected to login |
| Open `/interface.html` without login | User is redirected to login |
| Load profile page after login | Profiles are loaded from `/api/personas` |
| Add new profile with empty name | Error message appears |
| Add new profile with valid name | New profile card appears |
| Select a profile | Dashboard opens with selected persona |
| Dashboard loads | Content is loaded from `/api/content?persona=<id>` |
| Click Watch | Button changes to Watched |
| Click Like | Like state and count update |
| Add item to My List | Item appears in My List |
| Use search | Matching results appear |
| Search unknown title | No results message appears |
| Logout | Session ends and user returns to login |

## Why Manual Testing Was Added

Manual testing helps prove that the main user flow works correctly.

It also shows that authentication, protected routes, APIs, and frontend features were checked before submission.
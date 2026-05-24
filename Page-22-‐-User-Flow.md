
## Full User Flow

```text
User opens StreamFlix
↓
Login page loads
↓
Client-side validation checks the form
↓
Server-side validation checks the login request
↓
Server creates a session cookie
↓
User is redirected to the profile selection page
↓
Profile page requests /api/personas
↓
Profiles are rendered dynamically
↓
User selects a persona
↓
Dashboard opens with ?persona=<id>
↓
Dashboard requests /api/content?persona=<id>
↓
Server returns persona-specific content
↓
Frontend renders rows, cards, search, My List, likes, and watch state
↓
User actions are saved in localStorage
↓
User can logout
```

## Why This Flow Was Used

The flow is closer to a real streaming platform.

The user first logs in, then selects a profile, then sees content personalized for that profile.

## Data Flow

```text
JSON data
↓
Express API
↓
Fetch request
↓
JavaScript rendering
↓
User interface
```

This structure makes the project more organized than storing everything directly in the HTML or frontend JavaScript.
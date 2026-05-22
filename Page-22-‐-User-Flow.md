## Full User Flow

    User opens StreamFlix
            ↓
    Login page
            ↓
    Client-side validation
            ↓
    Server-side validation
            ↓
    Session cookie is created
            ↓
    Profile selection screen
            ↓
    User selects a profile
            ↓
    Main dashboard loads selected persona
            ↓
    User browses, searches, likes, watches, and saves content
            ↓
    User-specific state is stored in localStorage
            ↓
    User can logout

## Why This Flow Was Used

The flow follows a realistic streaming-platform experience.

Most streaming platforms separate account login from profile selection.

StreamFlix follows the same pattern:

- First, the user logs in.
- Then, the user chooses a profile.
- Then, the personalized dashboard loads.

## How the Selected Profile Affects the App

The selected profile is passed through the URL.

Example:

    interface.html?persona=roi

The dashboard reads this value and uses it to:

- Show the correct profile name.
- Show the correct avatar.
- Load the correct localStorage state.
- Display the correct My List.
- Display the correct liked titles.
- Display the correct watched titles.

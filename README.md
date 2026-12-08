# StorySpace frontend

This React + Vite frontend is redesigned to closely match the supplied StorySpace reference:

- Green/cream background and compact top navigation
- Following / For you / Popular navigation tabs
- Search bar in the header
- Personalized “Hi, [name]!” hero with storybook landscape banner
- Suggested story carousel with Pause and next controls
- Latest story grid with cover photos
- Save stories, story preview, write/publish story demo, saved stories menu
- Signup/Login demo screens

## Local images
All cover images and the hero image are bundled in `public/story-images/`. They are cropped from the provided design reference, so they display locally without external image URLs.

In React, use `/story-images/filename.jpg` to access them. The logo is `/storyspace-logo.svg`.

## Run
Open the folder containing `package.json` in VS Code, then run:

```bash
npm install
npm run dev
```

Open the localhost URL printed by Vite.

Authentication, saved stories, and story publishing are demo features stored in browser state/localStorage. A backend is needed for real user accounts and shared posts.

### Feed tabs
Clicking Following, For you, or Popular now changes both Suggested Stories and Latest Stories to that tab's own story set. The active tab is highlighted and the Latest Stories heading shows the selected feed.


Signup password validation: minimum 8 characters, uppercase and lowercase letters, a number, and one special character from !@#$%^&*. Name placeholder is generic. Frontend demo validation only; backend must enforce this for real accounts.

### Display name in greeting
The name field is required on both signup and login. The greeting uses the entered name rather than the email username. The demo uses a new localStorage name key so a previous email-prefix greeting won't stay cached; sign in again and enter your display name.

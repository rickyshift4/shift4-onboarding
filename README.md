# SHIFT4 Onboarding Flow

A modern, multi-step onboarding flow for restaurant payment system setup with conditional logic and premium features.

## Features

- **Payment Volume Assessment**: Captures monthly payment volume to qualify users for premium support
- **Conditional Onboarding**:
  - Users with >$50K/month qualify for dedicated Pre-Launch Specialist
  - Calendly-style time slot selection for scheduling specialist calls
- **Menu Status Check**: Determines if user has menu ready or needs more time
- **Menu Build Options**:
  - AI-powered scanning (fastest)
  - Self-service menu builder
  - Specialist-assisted build (premium only)

## Tech Stack

- Pure HTML/CSS/JavaScript
- Material Icons for UI elements
- Responsive design matching SHIFT4 brand guidelines

## Design Highlights

- Fixed progress bar showing "Upload Your Menu" step (step 5 of 9)
- Clean, modern interface inspired by Linear/Notion/Vercel
- Interactive choice cards with hover states
- Premium badges for exclusive features
- Conditional UI based on user qualification

## Live Demo

Open `index.html` in your browser to see the flow in action.

## User Flow

1. Enter monthly payment volume
2. (Conditional) Schedule call with specialist if qualified
3. Select menu status (have menu / still working on it)
4. Choose menu build method (AI scan / build myself / specialist)

## License

MIT

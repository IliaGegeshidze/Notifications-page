# Notifications Page

Interactive notifications feed built with React and Tailwind CSS, featuring unread counter tracking, bulk and single mark-as-read actions, and expandable private messages.

## Features

- **Live Unread Counter:** Automatically derives unread notifications count from state.
- **Mark All as Read:** Updates every notification immutably in one click.
- **Individual Read State:** Clicking an unread card or username marks it as read, switches the background to white, and removes the unread indicator.
- **Expandable Messages:** Toggle private message previews (such as `text` entries in `data.json`) with click-to-expand state.
- **Responsive Layout:** Centered card container with adaptive spacing and avatars across mobile and desktop viewports.

## Project Structure

```text
src/
├── components/
│   ├── Header.jsx
│   └── NotificationItem.jsx
├── data.json
└── App.jsx
```

## Getting Started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Start the development server:

   ```bash
   npm run dev
   ```

3. Build for production:

   ```bash
   npm run build
   ```

## State & Data Flow

- `App.jsx` owns `notifications` state initialized from `data.json`, computes `unreadCount`, and passes `markAllAsRead` and `markAsRead` down via props.
- `Header.jsx` renders `unreadCount` and triggers `onMarkAllRead`.
- `NotificationItem.jsx` manages local `isCommentOpen` state, handles read-state clicks, and stops event propagation on nested toggle interactions.
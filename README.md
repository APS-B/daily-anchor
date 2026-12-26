Daily Anchor

A lightweight, lavender-themed daily routine and step-tracking web app built for iPhone Safari and GitHub Pages.

Features

Day-of-the-week scheduling: Configure reminders for every day, weekdays, weekends, or specific days (Sun–Sat), with automatic daily filtering.

Low-Energy Mode: Switch between showing only feasible reminders, picking which items count as low-energy, or restoring the core 3 anchors.

12,000-step tracker: Quick step adjustments (-1k, +1k, +2k, Reset), manual entry, and ?steps= URL support for iOS Shortcuts.

Gestures & editing: Tap to complete, swipe to delete, drag handles to reorder within a category, and add/edit reminders in a modal.

Automatic midnight reset: Resets checkmarks and steps when a new local calendar day begins.

Calendar export: Exports timed reminders as an .ics file with RRULE recurrence.

Hosting & iPhone Setup

Upload the app HTML file as index.html to the root of your repository.

Enable GitHub Pages in Settings → Pages using the main branch and / (root).

Open https://aps-b.github.io/daily-anchor/ in Safari on your iPhone, tap Share → Add to Home Screen → Add.

Data & Privacy

All reminders, schedules, checkmarks, and step counts are stored locally in the browser via localStorage (daily_anchor_state_v3).

No backend server or account is required.

# Habit Stack Tracker

A simple, phone-first habit tracker inspired by the ideas in the book *Atomic Habits*. It is an independent project and is not official or endorsed. It installs to your home screen, works offline, and keeps your data on your device.

## What it does

- A short setup: pick a few starter habits (health, mind, work, or things to cut down), or add your own.
- Daily ticks with streaks. Schedule a habit every day, on weekdays, on specific days (for example Mon, Wed, Fri) or a number of times a week. Off days never break a streak.
- Each habit has a cue, an easy two-minute version and a few ways to make it stick. Starter text is marked **Suggested** until you edit it.
- Progress heatmap, weekly review, and backup, import and calendar reminders.
- "Look around with sample data" shows the app with made-up activity. One button clears it.

## Privacy

No accounts, no analytics, nothing is sent anywhere. Everything is stored in your browser on your device (IndexedDB, mirrored in localStorage). Use **App, Download backup** now and then, and before you clear browser data or change phones.

## Reminders

A web app cannot schedule its own phone alerts. **App, Daily reminders** makes a calendar file (.ics) with repeating morning and evening alarms at times you choose. Open it once and your calendar does the rest.

## Feedback

Please [open an issue](https://github.com/ranojoyster-hq/atomic-habits-tracker/issues) for bugs and ideas.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles and script |
| `manifest.webmanifest` | Install details: name, icons, colours |
| `sw.js` | Service worker for offline use |
| `icons/` | App icons, including a maskable one for Android |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

## Updating

After changing any app file, bump `VERSION` in `sw.js` so installed copies refresh the next time they are opened.

## Host it on GitHub Pages

Repository Settings, then Pages, then deploy from the `main` branch, root folder. The site appears at `https://<your-username>.github.io/<repo-name>/`.

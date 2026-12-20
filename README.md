# Atomic Habits Tracker (PWA)

A phone-first habit tracker built around the four laws of Atomic Habits. It installs to your home screen, works offline, and keeps your data on your device.

## Use it

1. Open the site on your phone.
2. Install it: on iPhone use Share, then Add to Home Screen. On Android use the browser menu, then Install app.
3. Open the **App** tab for backup, import and daily reminders.

## Your data

Everything is stored on the device (IndexedDB, mirrored in localStorage). Nothing is sent anywhere. Use **App, Download backup** now and then, and before you clear browser data or change phones.

To bring data over from the Claude artifact version, use **Copy my data** on its Plan tab, then paste it into **App, Import data** here.

## Reminders

A web app cannot schedule its own phone alerts. **App, Daily reminders** makes a calendar file (.ics) with repeating morning and evening alarms. Open it once and your calendar does the rest.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles and script |
| `manifest.webmanifest` | Install details: name, icons, colours |
| `sw.js` | Service worker for offline use |
| `icons/` | App icons, including a maskable one for Android |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

## Updating

After changing any app file, bump `VERSION` in `sw.js` (for example `ah-v2`). Installed copies pick up the new version the next time they are opened.

## Host it on GitHub Pages

Repository Settings, then Pages, then deploy from the `main` branch, root folder. The site appears at `https://<your-username>.github.io/<repo-name>/`.

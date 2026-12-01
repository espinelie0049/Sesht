# Sesht — Digital Life Management

Sesht is a lightweight digital-housekeeping app. It helps you maintain recurring routines, capture one-time reminders, and keep a reference directory of your digital accounts and storage.

## Run locally

This is a static app with no build step or package installation.

- Open `index.html` in a browser for a quick preview.
- For the full PWA/service-worker experience, serve the folder through a local web server (for example VS Code Live Server).

## Deploy with GitHub + Netlify

1. Extract the ZIP.
2. Create a new GitHub repository named `Sesht` (or your preferred name).
3. Put the contents of this folder in the repository root. `index.html`, `styles.css`, `app.js`, `netlify.toml`, `manifest.webmanifest`, and `sw.js` should be at the top level.
4. Commit and push to GitHub.
5. In Netlify, choose **Add new site → Import an existing project**, connect GitHub, and select the repository.
6. Build settings:
   - Build command: leave blank
   - Publish directory: `.`
7. Deploy. Netlify will automatically redeploy when you push changes to GitHub.

## Included in v1

- Overview with due, overdue, and completed counts
- Recurring maintenance routines (daily, weekly, monthly, quarterly, yearly, or custom day interval)
- One-tap completion and automatic next-date scheduling
- Pause/resume, edit, and delete routines
- One-time reminders and organization projects
- Directory for email addresses, accounts, subscriptions, storage locations, and important records
- Completion history
- Light/dark theme
- Custom maintenance categories
- JSON backup export and restore
- Responsive desktop/mobile layout and basic offline caching

## Data and privacy

All app data is stored in the browser's local storage on the device/browser where it was entered. It does not automatically sync between devices. Export a JSON backup regularly and import it on another device if needed. Clearing browser data can erase Sesht data.

The Directory is intended for descriptive notes and locations, **not passwords, recovery codes, or other credentials**. Use a dedicated password manager for those.

## Current limitations / future opportunities

- No direct Gmail, cloud-drive, browser, or account integrations in v1.
- No push notifications or cross-device account sync.
- Recurring monthly/yearly intervals use simple day-based scheduling (30/365 days); a future version can use true calendar-month scheduling.
- The app is designed to be deliberately lightweight. Add integrations only if they solve a recurring problem.


## Horus connection

Sesht can share a small, read-only activity summary with Horus using the
`horus.app.v1` `postMessage` contract. Sesht remains independent and continues
to store all records in `sesht.data.v1`.

- Open Sesht from the Sesht card or dashboard panel inside Horus.
- Sesht sends the summary to the referring Horus origin only; it does not use
  wildcard message targets.
- Horus validates the sender origin and the versioned payload before displaying
  the summary.
- The summary includes active routines, due today, overdue routines, items due
  within seven days, open and overdue reminders, directory-entry count, and
  completions this month.
- This is a live-window connection, not background synchronization. Open
  Sesht from Horus again after deploying updates to refresh the dashboard.

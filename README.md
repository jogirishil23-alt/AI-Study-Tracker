# Northstar — AI Study Tracker
# Author - Rishil Jogi

A responsive, offline-first study tracker for the 121-day plan (31 Dec 2026–30 Apr 2027).

## Files
- `index.html` — app structure
- `style.css` — responsive light/dark interface
- `app.js` — interactions, progress, revisions, backup, news and projects
- `data.js` — all 121 original spreadsheet rows, in order
- `assets/favicon.svg` — icon

## Run locally
1. Extract the project folder.
2. Open `index.html` in a modern browser. Most features work directly from the file.
3. For the AI news fetch, use a local static server (recommended): in the folder run `python -m http.server 8000`, then visit `http://localhost:8000`.

## GitHub Pages
1. Create a public GitHub repository, e.g. `ai-study-tracker`.
2. Upload all files and the `assets` folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Open the published URL shown by GitHub Pages.

## Data and backups
Progress is stored in this browser's localStorage. Use **Settings & backup → Export backup** regularly. Import a previously exported JSON file to restore it. Clearing browser data can erase local progress; GitHub Pages does not sync data between devices.

## Notes
- The AI updates page uses the public Hacker News Algolia API and displays an explicit error state if the request fails.
- Review dates are scheduled at +1, +3, +7 and +21 days, with no more than 3 reviews per date.
- Exam mode shifts future unfinished plan tasks and pending reviews by the selected number of days.
- The original `Done` values are represented as actual interactive checkboxes (the two initially TRUE rows are pre-checked).

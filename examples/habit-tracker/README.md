# Habit Tracker

A self-contained habit tracker web app. No dependencies, no build step,
no server — just open `index.html` in any browser.

## Features

- Add and delete habits
- Check off each habit per day over a rolling 7-day view
- Streak counter (with a 🔥 once you hit 3+ days in a row)
- Data persists in your browser via `localStorage`

## Usage

Open the file directly:

```bash
open examples/habit-tracker/index.html   # macOS
xdg-open examples/habit-tracker/index.html  # Linux
```

Or serve it locally:

```bash
npx serve examples/habit-tracker
```

Your habits are stored locally in your browser, so use the same
browser/device to keep your history.

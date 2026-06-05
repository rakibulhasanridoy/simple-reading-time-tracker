# 📖 Reading Time Tracker

A clean, offline-first web app for tracking your daily reading sessions. Log time manually or use the built-in stopwatch with lap support — everything is saved to your browser's local storage, no account needed.

---

## Features

- **Manual logging** — Enter hours and minutes for any date; sessions on the same date are merged automatically
- **Live stopwatch** — Start, pause, resume, and reset a real-time timer
- **Lap tracking** — Record split times while the stopwatch is running and see the full lap list
- **Auto-save** — Optionally auto-save stopwatch progress every 3 or 5 minutes
- **Session log** — A timestamped event log of every start, pause, resume, and save action
- **Weekly / Monthly views** — Switch between views to see your stats for the current week or month
- **Progress chart** — Bar chart with a moving average trend line, toggleable between weekly and monthly
- **Activity timeline** — A visual feed of all your logged sessions with delete support
- **Offline-ready** — No server, no login, all data lives in `localStorage`

---

## Getting Started

This is a single HTML file with no build step required.

**1. Clone the repo**
```bash
git clone https://github.com/rakibulhasanridoy/simple-reading-time-tracker.git
cd simple-reading-time-tracker
```

**2. Open the file**

Just open `reading-time-tracker.html` in your browser — that's it.

```bash
# On Windows
start reading-time-tracker.html

# On Mac
open reading-time-tracker.html
```

No npm, no bundler, no dependencies to install.

---

## How to Use

### Logging a session manually
1. Pick a date from the date picker
2. Enter the hours and minutes you read
3. Click **Add session** — it merges with any existing entry for that date

### Using the stopwatch
1. Click **Start** to begin timing
2. Click **Lap** to record a split (only available while running)
3. Click **Pause** to freeze the timer
4. Click **Save to log** to commit the time to a chosen date
5. Click **Reset** to clear everything

### Auto-save
While the stopwatch is running, select **3 min** or **5 min** from the "Auto-save every" toggle. The app will automatically save your progress at those intervals so you don't lose time if you forget to save.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Vanilla HTML / CSS / JS | Everything — no framework |
| [Chart.js 4.4.1](https://www.chartjs.org/) | Progress bar + trend line chart |
| [DM Serif Display + DM Sans](https://fonts.google.com/) | Typography |
| `localStorage` | Persistent data storage |

---

## Project Structure

```
reading-time-tracker/
└── reading-time-tracker.html   # The entire app in one file
```

---

## Screenshots

> Coming soon

---

## License

MIT — free to use, modify, and distribute.

---

## Author

**Rakibul Hasan**
[GitHub](https://github.com/rakibulhasanridoy) · [LinkedIn](https://linkedin.com/in/md-rakibul-hasan)

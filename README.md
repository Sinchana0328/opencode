# opencode

A small collection of hand-built, dependency-free web pages — a personal **portfolio**
and a **one-week study planner**. Both are plain HTML/CSS/JS and open directly in any
modern browser.

## Contents

| File | Description |
|------|-------------|
| `index.html` | Personal portfolio — dark, gradient-themed landing page |
| `study-plan.html` | Weekly study plan — warm "notebook" light theme with exact times |
| `study-plan.md` | Plain-Markdown version of the study plan |

## Preview

### Portfolio — `index.html`
- Sticky navigation and hero section with animated gradient avatar
- About, skills chips, project cards with pointer-follow glow
- Experience timeline, contact call-to-action, footer
- Scroll-reveal animations that respect `prefers-reduced-motion`

### Study Plan — `study-plan.html`
- Full **7-day timetable** with an exact time for every activity
- Sticky day tabs that highlight the current day automatically
- Colour-coded rows: study, breaks, meals, and sleep
- Week-at-a-glance table, daily checklist, and tips to stay consistent
- Print-friendly styles — print it and pin it to the wall

## Tech stack

- **HTML5** — semantic, accessible markup
- **CSS3** — custom properties, grid, flexbox, gradients, print styles
- **Vanilla JavaScript** — scroll reveal, pointer glow, current-day tab
- **Google Fonts** — Fraunces, Karla, JetBrains Mono (study plan only)

No build step, no frameworks, no dependencies.

## Run locally

Just open the files in a browser:

```bash
# Option 1 — double-click index.html, or:
xdg-open index.html        # Linux
open index.html            # macOS

# Option 2 — serve the folder
python3 -m http.server 8000
# then visit http://localhost:8000/
```

Useful URLs once serving:

- `http://localhost:8000/` → portfolio
- `http://localhost:8000/study-plan.html` → study plan
- `http://localhost:8000/study-plan.md` → raw Markdown plan

## Project structure

```
opencode/
├── index.html        # Portfolio page
├── study-plan.html   # Study plan (HTML version)
├── study-plan.md     # Study plan (Markdown version)
└── README.md
```

## Study plan at a glance

| Day | Main focus |
|-----|-----------|
| Monday | Mathematics + Programming |
| Tuesday | Physics + English |
| Wednesday | Chemistry / Biology + Mathematics |
| Thursday | Programming & Project |
| Friday | Full revision + practice test |
| Saturday | Mock test + analysis |
| Sunday | Light review + weekly planning |

Daily rhythm: wake at **6:00 AM**, 50/10 Pomodoro blocks, meals and exercise at fixed
times, lights out at **10:30 PM**.

## Author

**Sinchana** — [github.com/Sinchana0328](https://github.com/Sinchana0328)

## License

This project is open for learning and personal use.

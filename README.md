# Moodline — a daily journal with a mood chart

One entry a day is enough to see the shape of a month. Moodline keeps the writing short and the trend visible.

Live demo: https://moodline-dtz.pages.dev

## What it does

- Pick a mood from five faces, write one line, tag it (work, study, family, friends, health, rest, money) and save.
- A 14-day mood chart drawn as SVG, one point per day, gaps shown where no entry exists.
- Streak, entry count and 7-day average, all computed from the entries.
- Filter the list by tag, delete an entry, export everything as JSON.
- Validation on the way in: no mood or no text is refused with a message instead of saving a blank row.
- `ctrl`/`cmd` + `enter` saves.

Everything is stored in `localStorage` — no account, no server, nothing leaves the browser.

## Run it locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Structure

```
index.html   markup, styles, storage, chart and list rendering
```

Single file, no dependencies, no build step.

Built by [BOYKA](https://boyka-dev.pages.dev).

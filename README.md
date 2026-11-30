# Brainrot Tester

**A gamified quiz that measures attention span and dopamine habits, then roasts you with a chart and a personalised poem.** Flask backend, JSON-driven content, and a Matplotlib chart generated for every result.

**Live:** [brainrot-tester.onrender.com](https://brainrot-tester.onrender.com/) (Render free tier, so the first load can take a minute while it wakes up)

## Features

- Ten questions drawn at random from a pool of 40, scored across five dimensions: attention span, memory recall, focus control, dopamine dependency and mental fatigue
- Each answer scores 1 to 4; the 10 to 40 total is scaled to 100 and turned into a Brain Rot % (0% = perfect focus)
- Result tier with a roast, meme and auto-generated poem
- Per-result chart rendered server-side with Matplotlib, plus a top-10 leaderboard
- Sound effects and an animated, game-like UI

| Brain Rot % | Result |
|---|---|
| 0–25 | Sigma Focus God |
| 26–50 | Balanced Human |
| 51–75 | Reels Warrior |
| 76–100 | Brainrot Zombie |

## Tech stack

Python · Flask · NumPy · pandas · Matplotlib · HTML / CSS / JavaScript · Gunicorn on Render

## How it works

```
Browser (templates/, static/js/main.js)
   │  answers (A–D → 1–4 points)
   ▼
Flask (app.py) ── ResultAnalyzer: totals, scaling to 100, tier lookup (data/score_config.json)
   │             ── questions, memes, roasts from data/*.json
   ▼
Matplotlib chart (static/charts/) + result JSON ──▶ result screen
```

Questions, memes and scoring rules live in `data/` as JSON, so content changes need no code changes.

## Run locally

```bash
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000.

## Project structure

```
app.py              Flask app and ResultAnalyzer
data/               questions, memes, scoring config (JSON)
templates/          HTML pages
static/css, js      styles and quiz logic
static/assets       memes and sound effects
requirements.txt
```

## Ideas for later

Shareable result cards, comparing scores with friends, daily streaks, and a speed mode.

## Team

Built by a team of four, led by Taqi.

- Taqi: team lead
- Ujjwal: backend and most of the UI/UX
- Harsh: documentation
- Sahitya

For educational and experimental use.

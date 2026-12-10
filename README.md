# Explain it in Malayalam — PromptWars x 7Blocks

**Education track.** Paste a tough concept, get a simple explanation in plain
English **and** Malayalam, one everyday analogy, then exactly 3 practice
questions with short answers.

Built by Amal Narayan (Mar Athanasius College of Engineering, Kothamangalam)
for PromptWars x 7Blocks — 7Blocks with Google for Developers, via Hack2Skill.
Submission day: Thu 10 Dec 2026, 8:00 AM–5:00 PM IST. Finale 5:30 PM IST.

> Note: the exact Education problem statement is picked from the Challenges
> section of the Hack2Skill dashboard. No problem-statement wording is invented
> here — this demo is built generically for the Education track and can be
> adapted to the chosen statement's wording.

## What it does

- **Practical Learning Simulator** (the chosen Education problem statement, "Learn by experimenting, not memorizing"): an interactive Sampling Theorem simulator — sliders/number inputs for signal frequency (1–10 Hz) and sampling frequency (2–40 Hz), a live canvas showing the original sine wave, the sampled points and the rebuilt/aliased wave, the Nyquist rate shown and checked in real time, two one-click presets (correct rebuild, aliasing), and a guided predict-then-test task with feedback and hints.
- Text box: type or paste any concept (e.g. Fourier Transform).
- One-click worked examples: **Fourier Transform, Modulation, Sampling
  Theorem / Nyquist** — each fully written out in simple English and Malayalam,
  with one analogy and exactly 3 practice questions.
- Any other concept: a clear structured demo template (marked as such on the
  page). The Malayalam in the template is a general study guide in Malayalam,
  not a claimed translation of that specific term.
- Practice answers are hidden behind "Show answer" so you can test yourself.
- Client-side only: no API key, no account, no server, no data leaves the
  browser. Works on mobile; Malayalam renders with Noto Sans Malayalam
  (Google Fonts, with system-font fallback if offline).

## Run locally

```bash
cd build
python3 -m http.server 8000
# open http://localhost:8000
```

Or open `index.html` directly in a browser (double-click). No build step.

## Deploy to Google Cloud Run

The app is a single static file, served by nginx. Cloud Run needs a container
listening on `$PORT` (default 8080).

```bash
cd build
gcloud builds submit --tag gcr.io/PROJECT_ID/explain-malayalam .
gcloud run deploy explain-malayalam \
  --image gcr.io/PROJECT_ID/explain-malayalam \
  --platform managed --region asia-south1 --allow-unauthenticated
# Replace PROJECT_ID with your Google Cloud project from the
# Hack2Skill dashboard: Quick Links → Google Cloud Credit Claim Instructions.
```

The deployed URL from that command is the **Google Cloud Run URL** required
for submission.

`Dockerfile` (in this folder):

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
```

`nginx.conf` listens on port 8080, as Cloud Run expects.

## Files

- `index.html` — the whole app (HTML + CSS + JS, no build step)
- `Dockerfile`, `nginx.conf` — Cloud Run container
- `README.md` — this file
- `prompts.md` — prompts log (the explainer prompt and the topics tested)

## Prompts log

See `prompts.md`. The explainer prompt used:

> "Explain [concept] simply, in plain English and in Malayalam, for a
> first-year ECE student in Kerala. Use one everyday analogy. Then give
> exactly 3 practice questions with short answers."

Tested topics: Fourier Transform; Modulation; Sampling Theorem (Nyquist).

## Submission checklist (what is still needed)

- [x] Demo built (this folder)
- [ ] Selected Education problem statement (pick in Hack2Skill dashboard → Challenges)
- [ ] Public GitHub repo link
- [ ] Google Cloud Run URL (deploy with the commands above)
- [ ] LinkedIn post link (post before submitting; draft in the 9 Dec checklist)
- [ ] Submit on Hack2Skill, Thu 10 Dec 2026, 8 AM–5 PM IST (aim ~3:30 PM)

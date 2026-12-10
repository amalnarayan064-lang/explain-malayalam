# Prompts log — "Explain it in Malayalam" (PromptWars x 7Blocks, Education track)

Prompt quality is judged in this event, so every prompt actually used is
logged here. No prompt was run against a paid LLM API for this demo — the
three worked explanations below were written out in full (simple English +
Malayalam) and shipped as data in `index.html`, so the demo works offline
with no API key. The prompt is the spec they were written to.

## 1. The explainer prompt (the core prompt)

> "Explain [concept] simply, in plain English and in Malayalam, for a
> first-year ECE student in Kerala. Use one everyday analogy. Then give
> exactly 3 practice questions with short answers."

Rules applied to every answer, whatever the topic:

- Plain English first, no jargon without a one-line definition.
- Malayalam second, in simple everyday Malayalam, same points, same order.
- Exactly one everyday analogy (not two, not a technical example).
- Exactly 3 practice questions, each with a short answer (one or two lines).
- Answers hidden behind "Show answer" so the student tests themselves first.

## 2. Topics tested with this prompt

| Topic | Status | Analogy used |
|---|---|---|
| Fourier Transform | Fully written out (English + Malayalam, 3 questions) | A music chord — one sound, several notes |
| Modulation | Fully written out (English + Malayalam, 3 questions) | A radio station carrying your voice |
| Sampling Theorem / Nyquist | Fully written out (English + Malayalam, 3 questions) | Photos of a spinning wheel (aliasing) |

These three were the practice examples prepared 7–8 Dec 2026, in the same
depth/format: simple English + Malayalam, one analogy, 3 questions.

## 3. Topics NOT fully written out

Any other concept typed into the demo gets a structured **demo template**,
clearly labelled on the page. Its Malayalam is a general study guide in
Malayalam (how to break a concept into three steps, how to test yourself),
not a claimed translation of that specific term. No fake Malayalam
translation is invented for unknown terms.

## 4. The simulator (added 10 Dec 2026 for the chosen statement)

Chosen Education problem statement: **Practical Learning Simulator** — "Learn by experimenting, not memorizing." The Sampling Theorem is the single working simulation (MVP): sliders for signal and sampling frequency, live canvas (original wave + sampled points + rebuilt/aliased wave), Nyquist rate shown live, predict-then-test question with feedback. No prompt was run against an LLM for the simulator — the wave maths (sine, sampling, aliased frequency) is plain JavaScript in `index.html`.

## 5. Prompts NOT used

- No prompt was sent to an LLM API at runtime — the demo is client-side only.
- No prompt asked for exam answers, leaked questions, or a full textbook chapter.
- No problem-statement wording was invented: the exact Education problem
  statement is picked from the Hack2Skill dashboard Challenges section.

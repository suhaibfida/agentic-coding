# Agentic Coding course — working notes

## Writing style (always)

- Add only what matters. No slop, filler, or repetition.
- Keep it easy: short, plain English, short sentences, smooth flow — "like butter".
- Say each thing once, in the best place. Don't repeat a lesson in cards, callouts, checklists, or quiz answers.
- Explain hard words in place, briefly, the first time they appear.
- Keep optional extras collapsed so they don't slow the main path.
- Before finishing, read the page as a learner. If a line adds no new help, cut it.

## Page rules

- One self-contained HTML page per day: `day-01.html`, `day-02.html`, and so on. Reuse the same shell, CSS, theme toggle (`aiCourse.theme.v1`), and checklist pattern as Day 1.
- No external JS libraries. The only network request is the Allo font stylesheet. No `vh` units. Exactly two inline script blocks. Unique ids. Balanced tags and CSS.
- Check the work by running it: static check, headless layout probe (wide and narrow), and a visual pass in dark and light themes.
- Day 1+ app builds use `npx tsc --noEmit` and `npm run build`; there is no lint script.
- Update `README.md` when a day is added.
- Don't commit unless asked.

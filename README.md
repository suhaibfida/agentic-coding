# Agentic Coding

A self-paced, 7-day course for learning to build real software with coding agents. Each day is one HTML file that opens in your browser: a short plain-English lesson, clickable explainers, and a guided build you can finish in under an hour.

**Created by [Suhaib Fida](https://suhaibfida.dev)**
<img width="1299" height="569" alt="image" src="https://github.com/user-attachments/assets/22cc5631-325c-412a-bb34-9d7349a3590f" />


- Website: <https://suhaibfida.dev>
- GitHub: <https://github.com/suhaibfida>
- X: <https://x.com/suhaibfida>

---

## Start here

1. Open [`day-01.html`](day-01.html) in any modern browser — double-click it, or drag it into a browser window.
2. Read the "whole day in 60 seconds" box and the short lessons, then follow the build.
3. Try the 3-question quick check, then tick off the finish checklist at the end. Progress and your light/dark theme are saved in your browser.
4. When Day 01 is done, open [`day-02.html`](day-02.html) — context engineering and AGENTS.md. It upgrades the Focus Board you built on Day 01.

No install, no account, and no tracking. Each page makes just one network request — for the Allo font stylesheet. If you are offline, it uses your computer's own fonts instead.

### Day 01 at a glance

- **Read:** ~5 minutes for the four short lessons; the word list and extra graphs are optional
- **Build:** ~25 minutes (6 small steps, each with text you can copy)
- **Build stack:** Your agent sets up React + TypeScript with Vite (the tools used to build the page) and uses npm (a package manager that installs and runs things)
- **You'll need:** a folder on your computer and a coding agent app you already have installed (Claude Code, Codex, OpenCode, ...). These apps are often called "harnesses". T3 Code is the recommended control panel, but the lessons work with any of them.
- **Keep it simple:** learn the three basic ideas, then build and test one small app. Open the optional details only when you want to learn more.

### Day 02 at a glance

- **Read:** ~6 minutes for the three short lessons and the "pack the agent's desk" explainer; the word list is optional
- **Build:** ~25 minutes (5 small steps) — adds Low / Medium / High priorities and a "High first" sort to your Day 01 Focus Board
- **You'll need:** the Focus Board from Day 01, in `projects/day-01-focus-board/`. If you skipped that build, [the Day 01 build](day-01.html#build) takes about 25 minutes.
- **Keep it simple:** put the useful things on the agent's desk, leave the clutter off, and keep AGENTS.md short.

## What's in this folder

| Path | What it is |
| --- | --- |
| `day-01.html` | **Ready.** Agents, T3 Code, and your first build — how the agent loop works, what T3 Code adds and its permission modes, prompt vs AGENTS.md vs skill, Plan → Build → Check, a 3-question check, a short word list, and the Daily Focus Board build. |
| `day-02.html` | **Ready.** Context engineering and AGENTS.md — what context is, a "pack the agent's desk" explainer, what goes in AGENTS.md, a routine for keeping context fresh, a 3-question check, a short word list, and the Focus Board priority upgrade. |
| `projects/` | Created during Day 01. Suggested home for the apps you build — Day 01 creates `projects/day-01-focus-board/`, and Day 02 upgrades that same app. |
| `README.md` | This file. |

Days 3–7 will be added to this folder as their own `day-03.html` … `day-07.html` files when you ask for them.

## The 7-day roadmap

| Day | Topic | What you practice |
| --- | --- | --- |
| 01 | Agents, T3 Code and your first build | The agent loop, the control panel, the three places to give instructions, and a tested Daily Focus Board. |
| 02 | Context engineering and AGENTS.md | Show the agent the right files, rules, and memory — and nothing it doesn't need — then add priorities and a "High first" sort to the Focus Board. |
| 03 | Specs, plans and small steps | Turn a fuzzy idea into a clear plan, then build one thin slice that works from start to finish at a time. |
| 04 | Skills, tools and MCP | Package repeatable workflows as skills and connect the tools your agent is missing. |
| 05 | Checking, fixing and testing | Reproduce bugs first, add tests and files you can check, and run simple evals (repeatable quality checks). |
| 06 | Parallel agents, worktrees and helpers | Split separate pieces of work across agents and keep the project folder clean while you do it. |
| 07 | Review, ship and capstone | Review like an owner, open a pull request (a request to merge your changes), deploy (put it online), and combine the whole week in one app. |

## How each day is built

- **Plain English first.** A quick-start overview and "in plain words" notes before the deeper material.
- **Clickable explainers.** Tabs, graphs, and small playgrounds — for example, the context-window memory graph, the desk packer, and the freedom-vs-risk chart — so ideas are easier to see.
- **Copy-paste prompts.** Ready-to-use AGENTS.md templates, prompts, and commands to check your work.
- **Proof over vibes.** Every build ends with checks you do by hand, real command output, a reviewed diff, and a commit.
- **Your progress stays local.** Checklist and theme are stored in the browser with `localStorage` (the browser's built-in storage).
- **Works on phone and desktop.** The layout adapts to your screen, controls work with the keyboard, motion is reduced if you ask for that, and there are light and dark themes.

## Credits

**Course, writing, design, and build:** Suhaib Fida.

**Ideas and workflows** come from the thirteen builders in the Faculty list on each page:

- Dax Raad ([@thdxr](https://x.com/thdxr)) — SST, OpenCode
- Thariq Shihipar ([@trq212](https://x.com/trq212)) — OpenAI · previously Claude Code at Anthropic
- Lauren Tan ([@poteto](https://x.com/poteto)) — xAI; pstack; React Compiler core team
- Theo Browne ([@theo](https://x.com/theo)) — T3 Chat, T3 Code, t3.gg
- Cole Medin — the PIV loop
- IndyDevDan — Agentic Engineer
- Ray Amjad ([@RAmjad](https://www.youtube.com/@RAmjad)) — tutorials on coding with agents
- Riley Brown ([@rileybrownai](https://www.youtube.com/@rileybrownai)) — building AI apps for real businesses
- Addy Osmani ([@addyosmani](https://x.com/addyosmani)) — Anthropic (Claude Code); previously Google Chrome DX and Cloud AI
- Tibo Sottiaux ([@thsottiaux](https://x.com/thsottiaux)) — OpenAI, Codex
- Matt Pocock ([@mattpocockuk](https://x.com/mattpocockuk)) — AI Hero, creator of [mattpocock/skills](https://github.com/mattpocock/skills)
- Matt Peacock — the “Grill Me” requirements interview workflow, discussed in [Latent Space's AI Native Engineering episode](https://metacast.app/podcast/the-ai-engineer-podcast/uNjxKwgL/one-million-ai-engineer-special-how-stanford-teaches-ai-native-engineering-mihail-eric-monaco/0sci4zmB)
- Dara A. ([@daradoescode](https://x.com/daradoescode)) — [WhichAI.dev](https://whichai.dev/), interface design and AI tools

Plus the docs, essays, videos, and tools linked in the Sources section of each page.

All product names, tools, and trademarks belong to their respective owners. Public sources were checked when each page was written; agent tools and product details change quickly, so verify current behavior in the official docs.

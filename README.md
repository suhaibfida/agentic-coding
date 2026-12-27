# Agentic Coding

A self-paced, 7-day course for learning to build real software with coding agents. Each day is one self-contained HTML page: a short plain-English lesson, interactive explainers, and a guided build you can finish in under an hour.

**Created by [Suhaib Fida](https://suhaibfida.dev)**
<img width="1299" height="569" alt="image" src="https://github.com/user-attachments/assets/22cc5631-325c-412a-bb34-9d7349a3590f" />


- Website: <https://suhaibfida.dev>
- GitHub: <https://github.com/suhaibfida>
- X: <https://x.com/suhaibfida>

---

## Start here

1. Open [`day-01.html`](day-01.html) in any modern browser — double-click it, or drag it into a browser window.
2. Read the "whole day in 60 seconds" box, then work through the lessons and the build.
3. Tick off the finish checklist at the end. Progress and your light/dark theme are saved in your browser.

No install, no account, no tracking. The only network request is the Allo font stylesheet; if you are offline, the page falls back to system fonts.

### Day 01 at a glance

- **Read:** ~25 minutes
- **Build:** ~35 minutes
- **Build stack:** React + TypeScript with Vite (scaffolded by your agent, using npm)
- **You'll need:** a folder on your computer and an agent harness you already have installed (Claude Code, Codex, OpenCode, ...). T3 Code is the recommended control plane, but the lessons apply to any harness.

## What's in this folder

| Path | What it is |
| --- | --- |
| `day-01.html` | **Ready.** Agents, T3 Code & your first build — the agent loop, T3 Code as a control plane, prompt vs AGENTS.md vs skill, the trust ladder and PIV loop, a glossary, and the Daily Focus Board build. |
| `projects/` | Created during Day 01. Suggested home for the apps you build — Day 01 uses `projects/day-01-focus-board/`. |
| `README.md` | This file. |

Days 2–7 are added to this folder as their own `day-02.html` … `day-07.html` files when you ask for them.

## The 7-day roadmap

| Day | Topic | What you practice |
| --- | --- | --- |
| 01 | Agents, T3 Code & your first build | The loop, the control plane, the three instruction layers, and a verified Daily Focus Board. |
| 02 | Context engineering & AGENTS.md | Feed the agent the right files, rules, and memory — and nothing it doesn't need. |
| 03 | Specs, plans & vertical slices | Turn a fuzzy idea into a spec and a plan, then ship one thin end-to-end slice at a time. |
| 04 | Skills, tools & MCP | Package repeatable workflows as skills and connect the tools your agent is missing. |
| 05 | Verification, debugging & evals | Repro-first fixes, tests, artifacts, and simple evals you can re-run. |
| 06 | Parallel agents, worktrees & subagents | Split independent work across agents and keep the repo clean while you do it. |
| 07 | Review, ship & capstone | Review like an owner, open a PR, deploy, and combine the whole week in one app. |

## How each day is built

- **Plain English first.** A quick-start overview and "in plain words" callouts before the deeper material.
- **Interactive explainers.** Clickable tabs, sliders, and graphs — for example, the context-window budget and the autonomy-vs-risk chart — so ideas are easier to see.
- **Copy-paste prompts.** Ready-to-use AGENTS.md templates, prompts, and verification commands.
- **Proof over vibes.** Every build ends with manual checks, real command output, a reviewed diff, and a commit.
- **Your progress stays local.** Checklist and theme are stored in the browser with `localStorage`.
- **Works on phone and desktop.** Responsive layout, keyboard-accessible controls, reduced-motion support, and light/dark themes.

## Credits

**Course, writing, design, and build:** Suhaib Fida.

**Ideas and workflows** come from the builders featured in each day's Faculty section:

- Dax Raad ([@thdxr](https://x.com/thdxr)) — SST, OpenCode
- Thariq Shihipar ([@trq212](https://x.com/trq212)) — OpenAI; formerly Claude Code at Anthropic
- Lauren Tan ([@poteto](https://x.com/poteto)) — xAI; pstack; React Compiler core team
- Theo Browne ([@theo](https://x.com/theo)) — T3 Chat, T3 Code, t3.gg
- Cole Medin — the PIV loop
- IndyDevDan — Agentic Engineer
- Ray Amjad ([@RAmjad](https://www.youtube.com/@RAmjad)) — agentic coding workflows
- Riley Brown ([@rileybrownai](https://www.youtube.com/@rileybrownai)) — AI app building for real businesses
- Addy Osmani ([@addyosmani](https://x.com/addyosmani)) — Anthropic (Claude Code); prev Google Chrome DX & Cloud AI
- Tibo Sottiaux ([@thsottiaux](https://x.com/thsottiaux)) — OpenAI, Codex
- Matt Pocock ([@mattpocockuk](https://x.com/mattpocockuk)) — AI Hero, creator of [mattpocock/skills](https://github.com/mattpocock/skills)
- Matt Peacock — the “Grill Me” requirements interview workflow, discussed in [Latent Space's AI Native Engineering episode](https://metacast.app/podcast/the-ai-engineer-podcast/uNjxKwgL/one-million-ai-engineer-special-how-stanford-teaches-ai-native-engineering-mihail-eric-monaco/0sci4zmB)
- Dara A. ([@daradoescode](https://x.com/daradoescode)) — [WhichAI.dev](https://whichai.dev/), frontend design & AI interfaces

Plus the docs, essays, videos, and tools linked in the Sources section of each page.

All product names, tools, and trademarks belong to their respective owners. Public sources were checked when each page was written; agent tools and product details change quickly, so verify current behavior in the official docs.
# agentic-coding

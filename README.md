<p align="center"><img src=".github/readme/banner.png" alt="claude-skills: the right model, the right skills and the right helper for each job, for fewer tokens" width="100%"></p>

A Claude Code plugin (`zach-kit`) that makes Claude pick the right model, the right skills and the right helper for each job, so you get the same or better work for fewer tokens.

<p align="center"><img src=".github/readme/figures.svg" alt="10 skills, 4 model-locked helper agents, 2 hooks" width="760"></p>

## Why this exists

Claude works best when it uses the right tool for each step, but by default every step runs on the same big model and Claude only reaches for a skill if you remember to name it. That wastes tokens (the chunks of text Claude reads and writes, which is what usage is billed by) and leaves good skills sitting unused.

This repo is the fix, built up from daily use. A model router sends clear, checkable work down to cheaper models and keeps judgment calls on the strongest one. A skill router loads the right skills on big tasks without being asked. Hooks (small scripts Claude Code runs on its own at set moments) nudge Claude on big tasks and log which skills actually get used, so the weak ones can be cut.

### Example: one request, three models

You ask Claude Code: *"Add a CSV download button to the reports page and write tests for it."* With `zach-kit` installed, the big-task hook reminds Claude to load the skill router, and the model router splits the job:

| Piece | Who does it | Why |
|---|---|---|
| Plan the change | Main chat on Opus | Planning and judgment stay on the strongest model |
| Find every file that builds the reports page | `zach-kit:Explore` on Haiku | A plain search: clear, and easy to check |
| Build the button and tests from the plan | `zach-kit:builder` on Sonnet, high effort | Clear plan, and the tests prove it works |
| Fresh-eyes check before shipping | `zach-kit:reviewer` on Opus | The final review is never sent to a cheaper model |

Haiku costs $1 per million input tokens and Opus costs $4 (prices checked against Anthropic's docs in October 2026), so the search step runs at a quarter of the input price while the parts that need judgment stay on Opus.

**Quick install (Claude Code):** `claude plugin marketplace add ZbienVC/claude-skills`, then `claude plugin install zach-kit@zbien-skills`. Full options are in "Install everything once" below.

## How it works

```mermaid
flowchart LR
  ask["You ask for<br/>something big"] --> hook["Hook spots<br/>a big task"]
  hook --> skills["Skill router loads<br/>the right skills"]
  skills --> models["Model router<br/>splits the work"]
  models --> helpers["Helpers on Haiku,<br/>Sonnet and Opus"]
  helpers --> log["Canopy logs<br/>which skills ran"]
```

## Built with

<img src=".github/readme/stack.svg" alt="Built with Claude Code, Markdown, Node.js, Python, Playwright and three.js" width="620">

## What's inside

| Path | What it is |
|---|---|
| `.claude/skills/model-router/` | Picks the cheapest model and effort level that still gets top quality, and sends side work to the right helper. |
| `.claude/skills/handoff/` | Tells you when to stay, compact, start a fresh chat, or move to Claude Code, and writes the handoff for you. |
| `.claude/skills/no-ai-slop/` | Edits a draft so it sounds like the person who wrote it and hands back only the finished text, or flags the AI-slop lines without rewriting. Adapted from Peter Yang's no-ai-slop (MIT). |
| `.claude/skills/steerable-3d-scene/` | Builds a 3D view you can steer with a mouse, a trackpad or two thumbs (spin, tilt, pinch, twist, a button pad), with readable name tags. Includes the engine from the Switchyard redesign. |
| `.claude/skills/data-city-map/` | Decides what a 3D map means: shape = kind, size = amount of code, color = group, color strength = how recently touched. The Switchyard "city" rules. |
| `.claude/skills/command-center-screens/` | Layouts for status, inbox and crew pages that answer "what is wrong and what do I do first" fast: ranked lists, flick cards, one gauge strip. |
| `.claude/skills/skill-router/` | Picks the fewest skills that will make a visible difference to a job, prefers his own, and ends with a one-line receipt. |
| `claude-code/CLAUDE.user.md` | Zach's standing rules for Claude Code (auto-routing, case against, writing rules), to copy into `~/.claude/CLAUDE.md`. |
| `.claude/skills/awwwards/` | Builds a showcase website from one line: three concepts, one built, then a real-browser check and a fresh critic that scores screenshots against the Awwwards jury rubric, looping until every score is 8 or more. Needs Claude Code (Node, Playwright). Copied unchanged from Julio Barbosa's juliobsz/skills (MIT); see `SOURCE.md` in its folder. |
| `.claude/skills/arena/` | Makes many copies of Claude (100, or 16 with `--quick`) answer the same task with different strategies, attack each other, and get judged in a bracket until one answer is left. Claude Code only (needs Python and helper agents). Copied unchanged from Jake Schincariol's arena-skill (MIT); see `SOURCE.md` in its folder. |
| `.claude/skills/sharpen/` | Turns vague words in a request ("a swirl thing", "make it pop") into exact terms you pick from, then writes a precise brief to build from. Also sharpens a skill's own instructions with you. Shows options as small live previews with their real names, checks every screen against a Hard floor of pass or fail checks, and picks looks for everyday words ("premium", "clean") from a Style menu, fresh per project. Comes with a starter library, a per-project house rules file (`SHARPEN.md`), a glossary format and a shared card deck format. |
| `agents/` | Four Claude Code helpers (subagents), each locked to a model and effort level. |
| `.claude-plugin/` | Makes this repo a plugin marketplace with one plugin, `zach-kit`. See "Install everything once". |
| `hooks/route-big-tasks.mjs` | Reminds Claude Code to load the skill router (and Sharpen) when a message Zach typed looks like a big task. Stays quiet on automatic messages. |
| `hooks/canopy-skill-use.mjs` | Tells Canopy each time Claude Code loads a skill, so you can see which skills get used. |

## The agent pack

A subagent is a helper Claude that works in its own separate conversation and sends back a short summary. Each file's settings block at the top locks in which model it uses.

| Agent | Model | Effort | Job |
|---|---|---|---|
| `Explore` | Haiku | n/a | Read-only code search. Replaces the built-in Explore, which otherwise runs on your main model. |
| `bulk-editor` | Haiku | n/a | One exact change across many files. Skips anything customers will read. |
| `builder` | Sonnet | high | Builds from an approved plan. Stops instead of touching money, auth, or migrations. |
| `reviewer` | Opus | high | Fresh-eyes review of a finished change before you ship it. Never edits. |

The plugin installs the four agents in Claude Code as `zach-kit:Explore`, `zach-kit:builder`, `zach-kit:bulk-editor` and `zach-kit:reviewer`. The plugin's `Explore` does not replace the built-in one.

## Install everything once (plugin)

This repo is a plugin marketplace. A marketplace is a list of plugins Claude can install from GitHub, and a plugin is one bundle of skills, helper agents and hooks. The whole repo is one plugin called `zach-kit`.

**Best way, once for every device:** on claude.ai open Customize, then Plugins, then Add, then Add marketplace, and enter `ZbienVC/claude-skills`. Turn on "Sync automatically". The skills then show up in Claude chat (web, desktop and phone), in Cowork, and in Claude Code on any computer signed in with the same claude.ai account. New commits here reach every device on their own. Chat skips the hooks and agents; Claude Code loads them.

**Claude Code only, one computer:**

```
claude plugin marketplace add ZbienVC/claude-skills
claude plugin install zach-kit@zbien-skills
```

Claude Code asks for the Canopy key the first time (it is stored in the computer's secure store, not in a file). Leave it empty to skip the skill-use log on that computer.

Skills from the plugin show up as `zach-kit:<name>`, for example `zach-kit:sharpen`.

If you copied skills, the agents or the hooks into `~/.claude/` by hand before, delete those copies so nothing runs twice.

## Skill-use hook (Claude Code)

`hooks/canopy-skill-use.mjs` tells Canopy every time Claude Code loads a skill, so Canopy can show which skills you actually use and which never earn their keep. It gives up after 3 seconds and never blocks Claude. The plugin sets it up for you; the only input is the Canopy key.

Claude chats on claude.ai have no hooks, so there the skill router calls `canopy_log_use` at the end of a job instead.

## Auto-routing in Claude Code

Two pieces make Claude Code pick the right skills on big tasks without being asked, the same way claude.ai does through saved preferences.

1. **Standing rules:** copy the text of `claude-code/CLAUDE.user.md` into `~/.claude/CLAUDE.md` (Windows: `C:\Users\<you>\.claude\CLAUDE.md`). Claude Code reads that file in every project.
2. **Big-task nudge:** the plugin turns on `hooks/route-big-tasks.mjs` for you. It adds a one-line reminder to load `skill-router` (and `sharpen` when the message uses feel words) only when a message you typed looks like a big task. Quick questions and automatic messages (helper reports, finished background jobs, reminders) get nothing. It never blocks a message.

## Rules for anything added here
- Ninth grade reading level. Define technical terms in the same sentence.
- Never use em dashes.
- Check each skill's name and description with Canopy (`canopy_score`) until it grades strong before saving.

Model prices and settings in these files were checked against Anthropic's docs in October 2026. Re-check them when a new model ships.

---

Built by Zach Bienstock · [zachbienstock.com](https://zachbienstock.com)

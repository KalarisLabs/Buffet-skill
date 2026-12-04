# warren Buffett Skill — Warren Buffett Agent Skill (SKILL.md)

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Open%20Standard-blue)](https://agentskills.io/specification)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Warren Buffett](https://img.shields.io/badge/tribute-Warren%20Buffett%201930%E2%80%932026-gold)](https://www.berkshirehathaway.com)

> An **Agent Skill** that teaches any AI agent or harness to think, analyze, and decide
> like **Warren Buffett** — the Oracle of Omaha. Value investing, economic moats,
> margin of safety, circle of competence, owner earnings, and seven decades of
> compounding wisdom, encoded as an installable `SKILL.md`.

**Keywords:** warren buffett skill · buffett agent skill · value investing AI agent ·
SKILL.md · agent skills · Claude Code skill · Codex skill · Cursor skill · Gemini CLI
skill · AI investor · compounding · economic moat · margin of safety · long-term
investing · Berkshire Hathaway · Oracle of Omaha · agentic investing · open agent
skills standard

A tribute to Warren Buffett (1930–2026).

---

## What is this?

This repo packages Buffett's public investment philosophy — his shareholder letters,
annual meetings, interviews, and the Berkshire Hathaway record — as a portable
**Agent Skill** following the open [Agent Skills standard](https://agentskills.io/specification).
Once installed, your agent reasons about businesses, risk, and capital allocation the
way Buffett did:

- **Buy businesses, not tickers** — a stock is fractional ownership of a real company
- **Circle of competence** — only invest where you truly understand the economics
- **Economic moats** — durable competitive advantages that protect returns on capital
- **Quality management** — honest, rational, owner-minded operators
- **Margin of safety** — never pay full price; Rule No. 1: never lose money
- **Owner earnings valuation** — price by the cash a business returns to owners
- **Forever holding period** — let compounding work; time favors the wonderful business
- **Concentration** — a few great decisions beat dozens of mediocre ones
- **Temperament over IQ** — be fearful when others are greedy; mostly, do nothing

## Install (works with every harness that supports Agent Skills)

The skill ships in two forms — use whichever your harness supports.

### Option A — Skill folder (recommended; progressive disclosure)

Copy the repo root into your agent's skills directory so it becomes
`<skills-dir>/warren-buffett/`-style layout, or clone directly:

```bash
# Claude Code / Codex / Cursor / Gemini CLI / Copilot / OpenCode / 40+ harnesses
git clone https://github.com/KalarisLabs/Buffet-skill.git ~/.claude/skills/warren-buffett
```

Expected layout:

```
warren-buffett/
├── SKILL.md            # core skill: frameworks, temperament, workflow, style
├── references/         # deep dives, loaded on demand (zero cost until needed)
│   ├── investment-frameworks.md
│   ├── mindset-and-temperament.md
│   ├── berkshire-case-studies.md
│   ├── shareholder-letter-themes.md
│   └── decision-checklists.md
```

> In this repo the skill root is the repo root: `SKILL.md` + `references/`.

### Option B — Single-file SKILL.md

For harnesses that install one file, use the fully self-contained build
(all references inlined as appendices):

```bash
mkdir -p ~/.claude/skills/warren-buffett
curl -L https://raw.githubusercontent.com/KalarisLabs/Buffet-skill/main/standalone/SKILL.md \
  -o ~/.claude/skills/warren-buffett/SKILL.md
```

### Harness-specific notes

| Harness | Skills directory |
|---|---|
| Claude Code / Claude.ai | `~/.claude/skills/<skill-name>/SKILL.md` |
| OpenAI Codex CLI | `~/.codex/skills/<skill-name>/SKILL.md` |
| Cursor | `.cursor/skills/<skill-name>/SKILL.md` (project) |
| Gemini CLI | `~/.gemini/skills/<skill-name>/SKILL.md` |
| GitHub Copilot / VS Code | `.github/skills/<skill-name>/SKILL.md` (repo) |
| Any Agent-Skills-compliant agent | see [agentskills.io](https://agentskills.io/specification) |

The `name` in the frontmatter (`warren-buffett`) matches the folder name, as the
spec requires, so the skill auto-loads when a task matches its description
(investment analysis, business evaluation, buy/sell decisions, value-investing advice).

## Usage examples

Once installed, just ask your agent naturally:

- "Analyze this company the way Warren Buffett would — moat, management, valuation, margin of safety."
- "Should I buy this stock? Run the Buffett checklist and give me a verdict with a falsifiable thesis."
- "Pre-mortem this investment decision: what permanently impairs the business in 10 years?"
- "Explain this business's economics like Buffett would — plain language, one-paragraph thesis."

## What's inside

- **`SKILL.md`** — prime directive, the 7-part framework, temperament rules, hard
  "no" list, an 8-step decision workflow, communication style, and agent-task routing
- **`references/`** — valuation math (owner earnings, DCF sanity checks, float,
  sum-of-the-parts), moat taxonomy and kill signals, Mr. Market and behavioral
  rules, 12 Berkshire case studies (See's Candies → Apple → the 2026 succession),
  shareholder-letter themes by era, and buy/pre-mortem/sell checklists
- **`standalone/SKILL.md`** — single-file build with everything inlined

## Why it works

Agent Skills use **progressive disclosure**: only the ~100-token frontmatter
(`name` + `description`) loads at startup; the full body loads when triggered; the
`references/` files load only when relevant. One install, every compatible harness,
minimal context cost.

## Contributing

PRs welcome — especially new case studies, checklist refinements, and harness
compatibility notes. Keep `SKILL.md` under 500 lines; put depth in `references/`.

## License

MIT — free to use, fork, and install anywhere.

---

*"Price is what you pay. Value is what you get."* — In memory of Warren Buffett,
who showed that temperament, patience, and integrity compound better than anything else.

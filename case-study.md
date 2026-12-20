# The Working System

**A case study over 542 sessions, 1,512 prompts and 23,407 tool calls.**

Swapnil S. Karki / The Archive Library / Volume 21 / Working Method

Range: 2026-05-12 to 2026-12-20. Sources: live OpenCode database plus the 2026-12-07 backup database, deduplicated. Recorded model spend: $40.17.

---

## 00. The short version

The work is not a set of projects. It is a repeatable operating system:

**brief -> build -> verify -> deploy -> handoff**

The archive already contains the system. It has just never been written down in one place. This case study writes it down from evidence: 542 sessions, 1,512 user messages, 22,287 assistant messages, 23,407 tool calls, 58 compactions, 150 model switches and 92 agent switches.

The headline findings:

1. **You work in two modes.** 301 sessions are one prompt. 30 sessions carry 10 or more prompts. 50 sessions carry 50.4% of all tool calls. The work is concentrated in a few long iterative builds, surrounded by many one-shot tasks.
2. **December is the design era.** 284 of 542 sessions (52.4%), 862 of 1,512 prompts (57.0%) and 19,855 of 23,407 tool calls (84.8%) happened in December. Recorded spend in December was $5.06, 12.6% of the total. The centre of gravity moved from paid heavy models to free or cheap models doing tool-heavy design and verification work.
3. **Cost is concentrated, not spread.** `opencode-go/qwen3.6-plus` used 14 sessions and $27.78, 69.2% of all recorded spend. Stars & Pines used 18 sessions and $28.81, 71.7% of all recorded spend. The top five sessions cost $30.34, 75.5% of the total. One session cost $20.90.
4. **Your voice is compressed, not vague.** Median user message length is 68 characters. 1,052 of 1,512 messages are 350 characters or fewer. The short messages are commands, constraints and corrections: `go`, `only`, `never`, `faster`, `push`, `finish`, `why`, `again`, `still`. The long messages are pasted briefs and context, not conversation.
5. **The visual language is already a system.** Archive Language v0.5.1, Ember & Ink, Apon's maker-centred palette and the Archive Library's book language share one rule: **structure carries the identity, not decoration**. The tokens, type, geometry, motion grammar and do/don't list are specific enough to preflight before the first edit.
6. **The fastest gains are preflight, not more effort.** The archive repeats the same corrections: scope containment, anti-AI-slop reference matching, structure-not-palette, model routing, context handoff, deploy cache-busting, commit policy and output lint. Each one can become a check that runs before the first tool call.

---

## 01. The Problem

The archive is large enough to be a design material. It is also large enough to hide the pattern.

Across seven months there are 542 sessions. 12 have no user message. 301 have exactly one. 30 have ten or more. 340 sessions use tools. 80 sessions use more than 100 tool calls. 30 use more than 200. The top 50 sessions, 9.2% of the archive, carry 50.4% of all tool calls.

That shape matters. Most sessions are not long conversations. They are one-shot instructions, often with a pasted brief, a file, a screenshot or a URL. The long sessions are where the real building happens: the FinalPortfolio gates, the Apon storefront, the Stars & Pines audit, the Kasar research swarm, the job campaign, the helpdesk design system, the GamingPortfolio consoles.

The cost is not only $40.17. It is the repeated explanation. Every new session starts from zero unless the system is written down:

- The same visual rules get restated: warm ink and paper, ember orange as signal only, hairline rules, zero radius, no gradients on interface surfaces, no serif in Archive Language, mono metadata, asymmetric grids.
- The same model corrections get repeated: use NVIDIA for grunt work, use Sarvam for subagents, never GLM 5.3 Flash, avoid OpenCode Zen/Go spend.
- The same deploy issue gets rediscovered: the site still looks green after deploy, so assets need `?v=N` cache-busters.
- The same scope corrections get repeated: `only`, `keep the rest`, `remove ALL EXTRA INFO`, `one CTA`, `1 main`.
- The same anti-AI-slop critique gets repeated: `all elements look AI except functionality`, `not this cheap replica`, `make it look like a vinyl player`.

On 2026-11-30 you asked: **"also review all my chats and find faster things"**. The current request is the same ask, one level deeper. The answer is not a longer list of tools. It is a working system that recognises your intent and your visual language before the first edit.

---

## 02. The Thinking

Three principles run through the archive.

### 2.1 One archive, many views

The core design philosophy is stated in the personal design system brief:

> "One archive with four interfaces. The content stays connected. The perspective changes."

It later becomes five interfaces: Work, Universe, Map, RPG, Terminal. The same data feeds every view. The same rule applies to the working system: one source of truth for projects, tokens, rules, evidence and links. Do not duplicate the content to fit a view. Change the view.

### 2.2 Structure, not palette

A redesign changes composition, hierarchy, reading order and interaction. A new colour scheme alone is a failed redesign. The archive shows this in the FinalPortfolio gates, the Archive Language perspective cards, the Apon storefront and the GamingPortfolio consoles.

Your own correction on 2026-12-11:

> "they are still the same thing only visually different in the sense of a filter"

The same rule is written into the standing preferences:

> "Redesigns change structure, not palette. Re-compose layout, hierarchy, reading order. A new colour scheme alone is a failed redesign."

### 2.3 Evidence over memory

No status without an artefact. Screenshots are evidence. Commit subjects are evidence. A clicked button is not. The case study itself uses counts from the local databases, not impressions. Where the archive cannot prove something, it says so.

This is also why the Archive Library case studies use four fields: **problem, thinking, evidence, what it should be**. The evidence field is built from real commit subjects, not invented process.

---

## 03. The Evidence

### 3.1 The shape of the archive

| Month | Sessions | User messages | Tool calls | Recorded cost |
|---|---:|---:|---:|---:|
| 2026-05 | 76 | 248 | 984 | $1.23 |
| 2026-07 | 3 | 19 | 137 | $2.50 |
| 2026-08 | 50 | 145 | 1,138 | $26.04 |
| 2026-10 | 17 | 39 | 122 | $4.35 |
| 2026-11 | 112 | 199 | 1,171 | $0.99 |
| 2026-12 | 284 | 862 | 19,855 | $5.06 |
| **Total** | **542** | **1,512** | **23,407** | **$40.17** |

December alone is 52.4% of sessions, 57.0% of user messages, 84.8% of tool calls and 12.6% of recorded spend. The last four days, from 2026-12-16 11:18 to 2026-12-20, added 57 sessions, 314 user messages and 8,021 tool calls, 34.3% of all tool calls in the archive.

### 3.2 Two modes

| Measure | Value |
|---|---:|
| Sessions with zero user messages | 12 |
| Sessions with exactly one user message | 301 |
| Sessions with 10 or more user messages | 30 |
| Median user message length | 68 characters |
| Messages at or below 350 characters | 1,052 |
| Messages above 350 characters | 460 |
| Sessions with tool calls | 340 |
| Sessions with more than 100 tool calls | 80 |
| Sessions with more than 200 tool calls | 30 |
| Top 50 sessions' share of tool calls | 50.4% |
| Median active session duration | 4.6 minutes |
| Sessions longer than 60 minutes | 65 |

The one-shot mode is real. A single prompt with a file, a URL or a pasted brief is often enough. The long mode is also real. The top sessions by tool calls are almost all design, audit or verification builds:

| Tool calls | User messages | Date | Session |
|---:|---:|---|---|
| 432 | 10 | 2026-12-20 | Separate portfolio deployment |
| 422 | 14 | 2026-12-03 | Saree Image Selection |
| 417 | 17 | 2026-12-20 | helpdek |
| 397 | 10 | 2026-12-20 | Personal design system |
| 344 | 29 | 2026-08-12 | Stars & Pines repo baseline and P0-P2 plan (fork #1) |
| 330 | 4 | 2026-12-20 | Portfolio Feedback Checklist |
| 324 | 24 | 2026-12-13 | Pasted context |
| 313 | 1 | 2026-12-01 | Local Business Marketplace |
| 307 | 1 | 2026-12-15 | Implement Gate E Map |
| 304 | 3 | 2026-12-01 | Marketplace lifecycle |

The top sessions by user messages are different. They are iterative conversations, not one-shot builds:

| User messages | Tool calls | Date | Session |
|---:|---:|---|---|
| 37 | 157 | 2026-12-16 | Gmail response filters |
| 35 | 276 | 2026-12-18 | Clancy 1.9.7 PC setup check |
| 29 | 344 | 2026-08-12 | Stars & Pines repo baseline and P0-P2 plan (fork #1) |
| 26 | 266 | 2026-12-04 | Amen break inspired animation |
| 24 | 0 | 2026-11-10 | Research and plan workflow iteration |
| 24 | 146 | 2026-12-04 | Apon storefront build |
| 24 | 324 | 2026-12-13 | Pasted context |
| 21 | 300 | 2026-12-16 | Papa's UX feedback audit |
| 21 | 217 | 2026-12-17 | One main consolidation |
| 20 | 83 | 2026-12-10 | Swapnil Karki mindmap |

### 3.3 The tool stack

| Tool | Calls |
|---|---:|
| shell | 6,920 |
| read | 5,005 |
| execute | 3,017 |
| edit | 2,697 |
| write | 1,250 |
| bash | 1,066 |
| grep | 1,049 |
| patch | 450 |
| webfetch | 432 |
| glob | 418 |
| websearch | 296 |
| skill | 123 |
| subagent | 98 |
| todowrite | 86 |
| openchamber_render | 76 |
| openchamber_web | 61 |
| question | 59 |
| apply_patch | 47 |
| openchamber_report | 39 |
| playwright_browser_navigate | 36 |
| playwright_browser_take_screenshot | 24 |

The work is read-heavy and edit-heavy. Shell, read, execute, edit and write account for the majority of calls. Browser verification is present, but it is spread across many one-off Playwright calls and scripts. 136 sessions mention screenshots, Playwright, browser, Brave or Chrome. That is a reusable harness waiting to be written once.

### 3.4 The model economy

| Model | Sessions | Recorded cost | Tool calls |
|---|---:|---:|---:|
| opencode-go/gpt-6-luna | 67 | $3.75 | 2,640 |
| opencode-go/qwen3.5-plus | 60 | $1.06 | 382 |
| opencode/mimo-v2.6-flash-free | 40 | $0.00 | 1,095 |
| sarvam/deepseekv4.1-flash-1017 | 36 | $3.54 | 4,817 |
| opencode/big-pickle | 30 | $0.42 | 976 |
| opencode-go/minimax-m3.1-flash | 23 | $0.06 | 0 |
| opencode-go/mimo-v2.6-flash | 21 | $0.76 | 317 |
| opencode/muse-ember-1.1-free | 21 | $0.00 | 1,616 |
| nvidia/minimaxai/minimax-m3.1-flash | 19 | $0.00 | 1,026 |
| opencode-go/gpt-5.6-luna | 18 | $0.54 | 495 |
| opencode/hy4-flash-free | 16 | $0.11 | 1,049 |
| opencode/qwen3.6-plus-free | 14 | $0.11 | 355 |
| opencode-go/qwen3.6-plus | 14 | $27.78 | 721 |
| sarvam/sarvam-105b | 14 | $0.11 | 273 |
| opencode/deepseek-v4.1-flash-free | 12 | $0.00 | 843 |
| opencode-go/qwen3.8-flash | 11 | $0.42 | 1,957 |
| opencode/nemotron-3.5-lightning-free | 11 | $0.00 | 1,074 |

Cost concentration:

- `opencode-go/qwen3.6-plus`: 14 sessions, $27.78, 69.2% of all recorded spend.
- Stars & Pines cluster: 18 sessions, $28.81, 71.7% of all recorded spend.
- Top five sessions: $30.34, 75.5% of all recorded spend.
- Top session: $20.90, "Stars & Pines repo baseline and P0-P2 plan (fork #1)", 2026-08-12, `opencode-go/qwen3.6-plus`.

The lesson is not "never use paid models". It is that spend is concentrated in a few long sessions, so a routing guard and a spend warning at session start would have more effect than trimming many small calls.

### 3.5 The voice

Short messages, 350 characters or fewer, are the clearest record of how you actually talk to an agent. Counts below are hits across 1,052 short messages.

| Signal | Hits | What it sounds like |
|---|---:|---|
| go / continue | 126 | "go", "GOOO", "continue", "keep going" |
| tokens / context / model | 126 | "use NVIDIA for grunt work", "compact when needed", "never GLM 5.3 Flash" |
| never / don't / stop | 117 | "no commit without asking", "don't break anything", "remove all traces" |
| why / what | 104 | "why is this happening", "what all can be done" |
| faster / asap / now | 82 | "faster", "WORK FASTER", "can you go faster", "FAST" |
| github / git / repo | 73 | "push", "commit", "have 1 main" |
| audit / review / check | 70 | "audit", "review everything", "check now" |
| skills / mcp / agent | 57 | "use all skills", "subagent should always be Sarvam" |
| only / exactly | 55 | "use orange only", "name and price only", "ONLY BE text" |
| finish / done | 46 | "finish", "finish this now" |
| push / deploy | 45 | "push to live", "deploy", "ship it" |
| design / visual | 41 | "looks AI", "make it look like a vinyl player", "not this cheap replica" |
| fix / change / remove | 37 | "remove maut ka mela", "fix this", "change the font" |
| again / still | 31 | "still green", "keeps disappearing", "still hitting it" |
| screenshot / playwright | 25 | "use playwright", "check visually", "screenshot" |
| figma | 11 | "check figma", "if MCP is exhausted use Playwright" |
| case study | 5 | "plan a case study layer" |
| structure not palette | 5 | "still the same thing, only a filter" |
| specific visual | 3 | "very specific visual language" |
| no em dash | 1 | "bruh no em dashes" |

The voice is compressed. It is not vague. `only` is a scope contract. `never` is a hard constraint. `faster` means stop narrating and act. `why` means find the root cause. `again` and `still` mean the previous fix did not hold. `go` means the direction is approved.

### 3.6 The loop

The archive shows a repeatable loop:

1. **Brief.** A locked brief, a pasted context file, a screenshot, a URL or a one-line instruction.
2. **Build.** Read the repo, load the skill, write the smallest change, keep the existing content and routes.
3. **Verify.** Run the build, open the browser, take screenshots at desktop and mobile, check console errors, overflow, keyboard, reduced motion and live URLs.
4. **Deploy.** Commit, push, wait for Pages or Vercel, fetch the live URL, screenshot the deployed build.
5. **Handoff.** Write STATE, ARCHITECTURE, DECISIONS, VERIFIED, BLOCKERS, SAVEPOINT, CHEAPEST_NEXT_ACTION. Or write a handoff pack for another agent.

Evidence for the loop:

- 58 compactions across 34 sessions.
- 150 model switches and 92 agent switches.
- The Hermes handoff pack: 499 files, 7.5 MB, 473 sessions as of 2026-12-16.
- Gate B through Gate F locked briefs for FinalPortfolio, each with a verification script, screenshots at 1440 and 390, and a report.
- The Archive Library case studies: 20 volumes, each with problem, thinking, evidence and what it should be.

### 3.7 The friction

These are the repeated corrections. They are the best evidence for what can be done faster.

| Pattern | Short-message hits | What you say | What to do first |
|---|---:|---|---|
| Scope containment | 55 `only/exactly` | "Use orange only but keep the rest of the theme same." "Remove ALL EXTRA INFO, name and price only." "There should ONLY BE text and a symbol." | Restate the constraint, list what stays untouched, diff only the named surface. |
| Anti-AI-slop | 41 design/visual, 3 specific visual | "All elements look AI except functionality." "Not this cheap replica." "Make it look like a vinyl player." | Load the visual language, find a real reference, build a specimen, compare screenshots. |
| Structure not palette | 5 short, 176 all messages | "They are still the same thing, only visually different in the sense of a filter." | Write the structural change in one sentence before editing. Reject palette-only diffs. |
| Repeated bugs | 31 `again/still` | "The windmill keeps disappearing and reappearing." "Deploy changes, the site still is green." "Fig 02 still hitting it." | Reproduce live, find the root cause, fix, screenshot, then report. |
| Model routing | 126 tokens/context | "Use NVIDIA for grunt work." "Subagent should always be Sarvam." "Never GLM 5.3 Flash." | Route by task before the first call. Warn on paid models. Track spend. |
| Context and handoff | 58 compactions, 34 sessions | "Compact when needed." "Handoff to another agent, don't contaminate the directions." | Write STATE, SAVEPOINTS, DECISIONS, BLOCKERS at threshold. |
| Deploy and cache | 45 push/deploy | "Push to live." "The site still is green." | Bump `?v=N`, wait for Pages, fetch the live URL, screenshot. |
| Commit policy | 4 mentions | "No commit without asking." "Push when you can." | Ask before commit unless told. Report the savepoint. |
| Output lint | 1 no em dash | "Bruh, no em dashes." "Remove the emojis." | Lint output for em dashes, emojis, filler and exact identifiers. |
| Don't break anything | 117 never/don't/stop | "Don't break anything. Stop and see everything you done." | Run a regression check before and after. Stop and audit if something breaks. |
| Figma quota | 11 figma | "If the MCP is exhausted, use better Playwright." | Fallback to REST API or Playwright. Do not retry a dead MCP. |
| Duplicate projects | 73 github/git/repo | "Find the website most far along and delete all others." "Have 1 main." | Keep a canonical registry. Archive duplicates. Redirect old URLs. |

---

## 04. The Visual Language

This is the part that is easiest to lose in a generic summary. The archive is specific. These are the actual tokens, typefaces, rules and motion grammars.

### 4.1 The philosophy

From the personal design system brief, 2026-12-20:

> "One archive with four interfaces. The content stays connected. The perspective changes."

> "I do not want a conventional portfolio template with a different colour scheme. I want an information-design language that feels like a combination of an experimental design publication, a contemporary institutional archive, a cartographic information system, a personal research notebook and a carefully constructed interactive interface."

> "The unusual quality should come from composition, typography, information architecture and visual relationships."

> "The interface should look constructed rather than decorated."

> "Same information. Different perspective. Different material representation."

### 4.2 Archive Language v0.5.1

The current personal design system, implemented first in Portfolio Helpdesk.

**Colour roles**

| Token | Value | Role |
|---|---|---|
| graphite | `#131009` | warm ink, primary text, dark ground |
| surface | `#221B12` | raised panels on graphite |
| mineral | `#E8E4D8` | filled panels on paper |
| chalk | `#F2EEE2` | page base |
| signal | `#E4572E` | ember orange, information signal only |
| structure | `#9C917C` | rules and glyphs on dark |
| text secondary | `#4E4636` | body copy on paper |
| text label | `#5C5443` | mono labels on light |
| rule hairline | `#DBD4C2` | minor structural line |
| rule on fill | `#CFC8B4` | minor line on cream panels |
| dark hairline | `#3E3423` | minor line on dark |
| dawn | `#EFE3D2` | first light on the paper |
| dusk | `#EADCCB` | the day ends warm, not grey |

**Typography**

| Role | Family | Notes |
|---|---|---|
| Display | Space Grotesk | flat terminals, angular G, tight tracking |
| Body | IBM Plex Sans | neutral, readable |
| Metadata | IBM Plex Mono | uppercase labels, coordinates, numbering |

- Tracking: display `-0.035em`, headline `-0.025em`, label `0.14em`.
- Scale: hero `clamp(52px, 8.2vw, 104px)`, title `clamp(40px, 5.6vw, 72px)`, statement `clamp(24px, 3.4vw, 40px)`, panel `clamp(30px, 3.2vw, 42px)`, section `clamp(30px, 3.4vw, 44px)`.
- Line heights: display `0.98`, heading `1.04`, body `1.6`.
- No serif. No decorative italics. No luxury magazine typography.

**Space and geometry**

- Spacing scale: `6, 12, 18, 26, 38, 56, 80, 112`.
- Shell max: `1180px`.
- Radius: `0px`.
- Hairline rules, numbered blocks, asymmetric grids, deliberate alignment shifts, technical annotations, large typographic identifiers.
- No shadows, no glass, no gradients on interface surfaces, no floating cards, no blobs, no excessive pills.

**Motion**

| Token | Value |
|---|---|
| fast | 120ms |
| base | 180ms |
| enter | 420ms |
| ambient | 63s |
| ease structural | `cubic-bezier(0.2, 0.6, 0.3, 1)` |
| ease sine | `cubic-bezier(0.45, 0.05, 0.55, 0.95)` |
| ease spring | `cubic-bezier(0.3, 1.4, 0.55, 1)` |
| ease fall | `cubic-bezier(0.55, 0.05, 0.95, 0.6)` |

### 4.3 Ember & Ink

The parent FinalPortfolio language. Dark warm editorial: bone text on deep charcoal, one ember accent, Instrument Serif for display, Instrument Sans for body, JetBrains Mono for the record, hairlines as architecture.

| Token | Value |
|---|---|
| bg0 | `#100f0d` |
| bg1 | `#161311` |
| bg2 | `#1c1917` |
| bg3 | `#26221e` |
| ink | `#ebe7dd` |
| ink2 | `#a29c91` |
| ink3 | `#726d63` |
| ink4 | `#514c44` |
| ember | `#e4572e` |
| ember hi | `#f07a44` |
| sage | `#9caa8b` |
| gold | `#d9a441` |
| violet | `#a492c9` |

- Radius: `3px`.
- Film grain: `0.033` opacity.
- Ember wash: two radial gradients at the top, one at 78% -6%, one at 6% 12%.
- Selection: ember on `#16100c`.
- Focus: `2px` ember outline, `3px` offset.

Archive Language warmed its neutrals to these values so the helpdesk and the portfolio read as one house.

### 4.4 Apon and Cott

The commerce language. Maker dignity, "dressed up, homegrown", Bengal-rooted spatial geometry, not a complicated tech dashboard.

| Token | Value |
|---|---|
| ivory | `#FAF7F2` |
| paper | `#F3EEE6` |
| surface | `#FFFEFC` |
| ink | `#1F1B18` |
| muted | `#716A63` |
| indigo | `#1B2350` |
| sindoor | `#A8232F` |
| sindoor hover | `#891B25` |
| gold | `#B08D57` |
| silver | `#D9DDE7` |
| line | `#D9D0C4` |

- Type: Cormorant Garamond display, Inter body, Noto Serif Bengali for Bengali text.
- Grid: 48px vertical lines, 84px horizontal lines, masked to the right, opacity 0.2.
- Ambient thread: 10s linear loop.
- Motion: low-opacity whispers, not literal Easter eggs. West Bengal references stay subtle and researched. No decorative motion on bag, checkout or confirmation.
- Eight generated prototype sarees: four Everyday, four Festive. They are not verified stock. Demo prices are labelled.

### 4.5 The Archive Library

The case study layer. Warm paper, ink, ember, serif and mono, books on shelves.

| Token | Value |
|---|---|
| ink | `#141210` |
| paper | `#f3eee4` |
| paper 2 | `#ebe4d7` |
| muted | `#716858` |
| line | `#d5cbb9` |
| accent | `#a04e24` |
| accent soft | `#f0dfd1` |
| dark | `#1b1815` |
| page | `#fbf7ec` |
| wood 1 | `#9c7d5f` |
| wood 2 | `#6e523a` |

- Type: `ui-serif, Georgia, Times New Roman, serif` for display and body, `ui-monospace, SFMono-Regular, Menlo, Cascadia Mono, monospace` for metadata.
- Four shelves: Portfolio, Commerce, Client & Place, Research & Systems.
- Four ways to read: Bound, Scroll, Brief, Evidence.
- Each volume: problem, thinking, evidence, what it should be.
- The library is built from live builds, real commit history and recorded user flows.

### 4.6 Motion grammar

The helpdesk world is the clearest statement of the motion language.

- **22 named families**: mechanical (rot, blink, march, scan, beacon, ring-swing, hinge, crane-slew, signal-cycle, train-run, drip), organic (drift, sway, breathe, fall, roll, glow-lit, storm-flash, sail-drift), animal (tumble, flutter, bob, flap, walk-gait, pedal, cart-clip, flap-carry, fall-slow, peek, dangle, perch-land, scurry, ped-stride), celestial (twinkle, draw, flash), magical (dissipate, streak), urban (traffic-run, neon-buzz, beacon-blink), atmospheric (shadow-pass, page-tumble, rise, marquee, wiggle), interface (notice-swap).
- **The 7s world beat**: mechanical and urban loops land on exact multiples of 7s. Organic life is detuned 3% to 18% off the grid. Machines keep time; living things approximate it. The result is polyrhythm, not screensaver hum.
- **Events answer each other**: storm -> lights, bell -> wire birds, door -> notice -> lamp, train -> crossing lamp and cat. Rare events have a lock so there is one centre of attention.
- **Reduced motion parks the world**: every loop has a valid rest state. Under `prefers-reduced-motion`, nothing is scheduled.
- **Ambient speed**: 63s or 64s for the village clock. Interface motion is 120ms to 180ms. Enter is 420ms.
- **No shared cadence**: nothing shares a cadence twice on screen.

### 4.7 Do and don't

**Do**

- Use ember orange as an information signal: live states, lit windows, beacons, crossing lamps, CTAs, entry markers, key phrases.
- Use mono uppercase metadata, grotesk headings, hairline rules, numbered blocks, asymmetric grids, deliberate alignment shifts.
- Use real screenshots, real commit subjects, real links and honest gaps.
- Keep mobile first-class. Recompose for small screens, do not scale down.
- Respect `prefers-reduced-motion`. Keep focus states, selection and scrollbars intentional.
- Keep one archive and many views. Change the perspective, not the facts.
- Use the smallest change that satisfies the constraint. Keep the rest untouched.

**Don't**

- Don't use gradients on interface surfaces, glassmorphism, drop shadows, rounded cards, blobs or random floating shapes.
- Don't use serif or decorative italics in Archive Language.
- Don't use chartreuse, terracotta, beige, cream, brown or muted gold as the default AI portfolio palette.
- Don't use generic three-column SaaS layouts or excessive pill tags.
- Don't use stock concepts, literal Easter eggs or franchise artwork.
- Don't make a palette-only redesign and call it a redesign.
- Don't use em dashes. Don't use emojis in the UI. Don't use filler.
- Don't claim a test, deploy or verification that did not happen.
- Don't commit without asking unless the user said to push.
- Don't retry a dead MCP or a broken command blindly. Diagnose first.

### 4.8 Specimen

The five access points, in the language:

| No. | Perspective | What it is | Coordinate |
|---|---|---|---|
| 01 | Work | The narrative, editorial, case studies | `DATA: COMMON` |
| 02 | Universe | The relationships, the map of the archive | `DATA: COMMON` |
| 03 | Map | The structure, the spatial index | `DATA: COMMON` |
| 04 | RPG | The identity, the character sheet | `DATA: COMMON` |
| 05 | Terminal | The programmer's layer, the console | `DATA: COMMON` |

---

## 05. What Can Be Done Faster

These are the concrete opportunities. Each one is tied to a signal you already use and an example from the archive.

### 5.1 Scope contract

**Signal:** `only`, `never`, `don't`, `keep the rest`, `remove`, `one`, `1 main`.

**What you mean:** change this one thing and leave everything else alone.

**Preflight:** restate the constraint in one line, list the surfaces that must stay untouched, diff only the named surface, and report what did not change.

**Example:** "Use orange only but keep the rest of the theme same" became a one-token change to `--signal`, not a redesign. "Remove ALL EXTRA INFO, name and price only with a colour circle at most" meant strip the card, not restyle it.

**Gain:** fewer over-edits and fewer rollback turns.

### 5.2 Visual language preflight

**Signal:** `make it look like X`, `looks AI`, `not this cheap replica`, `match the aesthetics`, `make it look like a vinyl player`.

**What you mean:** do not build a generic UI. Find the real reference, extract its structure, and build a specimen in the house language.

**Preflight:** load the tokens and do/don't list, find one real reference, write the structural translation in one sentence, build a small specimen, compare screenshots before scaling.

**Example:** GamingPortfolio's six selector consoles: desktop, PSP, PS2, PS Vita, Xbox, NDS. The correction "all elements look AI except functionality" led to the PCB switchboard, the vinyl player, real game icons and movable icons.

**Gain:** fewer "looks AI" rounds.

### 5.3 Structure check

**Signal:** `still the same thing`, `only a filter`, `redesign`, `change the structure`.

**What you mean:** change the composition, hierarchy, reading order or interaction, not just the palette.

**Preflight:** write the structural change in one sentence before editing. If the sentence is only about colour, stop.

**Example:** FinalPortfolio Gate B to Gate F: locked briefs, one structural change per gate, verification screenshots, no palette-only passes. Archive Language's five perspective cards: each card is a variant of one skeleton, not a clone.

**Gain:** redesigns that actually read as redesigns.

### 5.4 Verification harness

**Signal:** `check`, `verify`, `screenshot`, `playwright`, `use the browser`, `check visually`.

**What you mean:** prove it in a real browser at desktop and mobile, not in a unit test.

**Preflight:** one reusable `verify-visual.mjs` project action: 1440, 820, 390 and 320 widths; horizontal overflow; console errors; keyboard focus; reduced motion; screenshots; live URL fetch.

**Example:** 136 sessions mention screenshots, Playwright, browser, Brave or Chrome. The same script is rewritten in many of them. The helpdesk verification script checks fonts, console, overflow, tab order, details toggle, tracker updates and reduced motion.

**Gain:** one script instead of dozens, and fewer "verified" claims without a screenshot.

### 5.5 Deploy checklist

**Signal:** `push`, `deploy`, `live`, `the site still is green`.

**What you mean:** ship it, confirm the live URL serves the new build, and do not let cache hide the change.

**Preflight:** bump `?v=N` on assets, commit, push, wait for the Pages or Vercel run, fetch the live URL, screenshot the deployed build, report the commit hash.

**Example:** "deploy changes the site still is green" led to `?v=4` cache-busters and the warm palette swap. Later deploys moved to `?v=8`.

**Gain:** no stale-green ghosts.

### 5.6 Model routing guard

**Signal:** `use NVIDIA for grunt work`, `subagent should always be Sarvam`, `never GLM 5.3 Flash`, `avoid Zen/Go spend`.

**What you mean:** route by task and protect the quota.

**Preflight:** a small routing table at session start. Strong model for payments, security, architecture and hard debugging. NVIDIA for grunt work. Sarvam for subagents. Free or cheap models for summaries and breadth. Warn before a paid model is used on a long session.

**Example:** `opencode-go/qwen3.6-plus` used 14 sessions and $27.78, 69.2% of all recorded spend. Stars & Pines used 18 sessions and $28.81, 71.7%. The top five sessions cost 75.5% of the total.

**Gain:** cost and quota control where it actually matters.

### 5.7 Context handoff at threshold

**Signal:** `compact when needed`, `handoff to another agent`, `don't contaminate the directions`, `context is 70% done`.

**What you mean:** preserve the state before the context is gone, and do not let the next agent re-litigate the direction.

**Preflight:** at a threshold, write STATE, SAVEPOINTS, DECISIONS, BLOCKERS and the exact next action. Keep the locked brief as the only source of direction. Do not paste the whole chat.

**Example:** 58 compactions across 34 sessions. The Hermes handoff pack: 499 files, 7.5 MB, 473 sessions as of 2026-12-16. Gate briefs with "do not revisit, soften, reinterpret or improve the locked decisions".

**Gain:** fewer cold starts and fewer direction resets.

### 5.8 Canonical registry

**Signal:** `have 1 main`, `delete all others`, `remove all traces`, `find the website most far along`.

**What you mean:** one canonical project, one live URL, one name. Archive the rest.

**Preflight:** a registry of projects with canonical repo, live URL, aliases, status and archive links. When a duplicate appears, archive it and redirect the old URL.

**Example:** Apon, AponFinal, Cott and Shantipur. FinalPortfolio, SpacePortfolio, RPGPortfolio, StudioPortfolio and GamingPortfolio. "Maut ka mela" appearing where it should not.

**Gain:** less confusion for you, for visitors and for agents.

### 5.9 Commit and push policy

**Signal:** `no commit without asking`, `push when you can`, `push to live`.

**What you mean:** do not commit or push unless the instruction is explicit. When it is explicit, ship and report the savepoint.

**Preflight:** a one-line policy at session start: ask before commit by default; push when told; report commit hash and live URL.

**Example:** "no commit without asking" on 2026-08-12. "push it when you can" on 2026-12-20. Both are clear. The agent should not guess between them.

**Gain:** trust and fewer accidental commits.

### 5.10 Output lint

**Signal:** `no em dashes`, `remove the emojis`, `exact`, `only`.

**What you mean:** keep the writing clean and the identifiers exact.

**Preflight:** lint the final output for em dashes, emojis, filler, paraphrased identifiers and unverified claims.

**Example:** "bruh no em dashes" on 2026-12-17. "remove the emojis and typographies, the mode selector there should ONLY BE text and some symbol" on 2026-12-16.

**Gain:** fewer small corrections.

### 5.11 "What all" menu

**Signal:** `what all can be done`, `what all cool thing added`, `ideate how to make it even more crazy`, `what all can you do`.

**What you mean:** do not pick one path silently. Show the menu, ranked by impact and effort, then recommend one.

**Preflight:** when the user asks "what all", return 3 to 5 options with a one-line trade-off each, and a clear recommendation.

**Example:** "what all cool thing added that i might not have understood" on 2026-12-20. "ideate how to make it even more crazy in the respect of how to evolve" on 2026-12-20. The current request is the same shape.

**Gain:** better exploration without losing momentum.

### 5.12 Case study layer

**Signal:** `case study`, `problem statement`, `what was thought`, `what it should be`.

**What you mean:** show the thinking, not just the output. Use real commit evidence, real screenshots and honest gaps.

**Preflight:** every case study has four fields: problem, thinking, evidence, what it should be. Evidence is commit subjects and real screenshots. Gaps are marked, not filled.

**Example:** the Archive Library has 20 volumes, four shelves and four reading modes. This volume is the 21st.

**Gain:** a portfolio that shows process, not just a gallery.

---

## 06. What It Should Be

The case study should become a working manual, not a PDF.

### 6.1 The files

1. **`WORKING-SYSTEM.md`** at the root of every active project. One page: identity, visual language tokens, do/don't, model policy, verification commands, deploy checklist, commit policy, output lint, canonical links.
2. **`visual-language.json`** with the tokens and rules. Agents load it before design work. It is the machine-readable version of Archive Language v0.5.1 and Ember & Ink.
3. **`verify-visual.mjs`** as a project action. One command: 1440, 820, 390, 320; overflow; console; keyboard; reduced motion; screenshots; live URL.
4. **`deploy-checklist.md`**. Cache-bust `?v=N`, commit, push, wait for the run, fetch the live URL, screenshot, report the hash.
5. **`model-policy.md`**. Routing table, spend guard, quota notes, fallback order.
6. **`session-to-case-study.py`**. Reads the local OpenCode database, extracts prompts, tool calls, models, costs and outcomes, and emits a draft with problem, thinking, evidence and what it should be. This case study is the first output.
7. **`case-study` volume** in the Archive Library. Problem, thinking, evidence, what it should be. Real commit subjects, real screenshots, honest gaps.

### 6.2 The first inheritance test

The cheapest next action is to turn this case study into `WORKING-SYSTEM.md` and `visual-language.json` at the root of FinalPortfolio and Portfolio Helpdesk, then run the first inheritance test on the next project. If the next project can inherit the tokens, the rules and the verification harness without re-explaining them, the system works.

### 6.3 What success looks like

- The first reply names the constraint and the untouched surfaces.
- The first design move is structural, not a palette swap.
- The first verification is a screenshot at desktop and mobile, not a claim.
- The first deploy bumps the cache-buster and checks the live URL.
- The first model call follows the routing table.
- The first handoff is a state file, not a summary.
- The first case study has evidence, not adjectives.

---

## 07. Appendix

### 7.1 Method

- Parsed the live OpenCode database at `C:\Users\swapn\.local\share\opencode\opencode.db` and the 2026-12-07 backup at `C:\Users\swapn\OpenCode_Backup_20261207_192647\Sessions\opencode\opencode.db`.
- Deduplicated by session id. Included legacy sessions from the backup's older schema.
- Extracted user messages, assistant text, tool calls, models, costs, compactions and timestamps.
- Separated short messages (350 characters or fewer) from long messages (pasted briefs and context).
- Read the built sites and design docs: Portfolio Helpdesk `assets/tokens.css` and `README.md`, FinalPortfolio `src/site/site.css` and `src/styles.css`, Apon `src/styles.css`, the Archive Library `data.js`, `app.js` and `styles.css`, and the Hermes handoff pack.
- Counted intent signals with regular expressions. Counts are approximate and include quoted text inside pasted briefs where noted.

### 7.2 Caveats

- Counts are from local databases, not a hosted analytics service.
- Some sessions are empty, one-off tests or connection checks. They are included in the total.
- Recorded cost is model cost recorded by OpenCode, not subscription spend.
- Project clusters are heuristic. "Other / system" includes one-off chats, setup tasks and general PC work.
- Quotes are verbatim, including typos, because the typos are part of the voice.
- The archive cannot prove what was not recorded. Where evidence is missing, this study says so.

### 7.3 Sources

- `C:\Users\swapn\.local\share\opencode\opencode.db`
- `C:\Users\swapn\OpenCode_Backup_20261207_192647\Sessions\opencode\opencode.db`
- `C:\Users\swapn\hermes-handoff\00-HANDOFF.md` to `08-hermes-notes.md`
- `C:\Users\swapn\Downloads\personal-design-system-2026-12-19.md`
- `C:\Users\swapn\Downloads\helpdesk\portfolio-helpdesk\assets\tokens.css`
- `C:\Users\swapn\Downloads\helpdesk\portfolio-helpdesk\README.md`
- `C:\Users\swapn\Downloads\FinalPortfolio\src\site\site.css`
- `C:\Users\swapn\Downloads\FinalPortfolio\src\styles.css`
- `C:\Users\swapn\aponfinal_2\aponfinal\aponfinal~\apon-final\src\styles.css`
- `C:\Users\swapn\AppData\Local\Temp\opencode\case-studies-tar\archive-library\data.js`
- `C:\Users\swapn\AppData\Local\Temp\opencode\case-studies-tar\archive-library\styles.css`

### 7.4 The one-line version

**You are not asking for more output. You are asking for the system to recognise the constraint, the reference and the evidence before it starts.**

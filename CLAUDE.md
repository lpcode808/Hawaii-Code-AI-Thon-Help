# CLAUDE.md — Hawaii Code AI-Thon Help

Project-specific guidance. Universal principles are in `~/.claude/CLAUDE.md`.

## What This Is

Workshop materials for a **beginner AI vibe-coding hackathon** for **middle & high school students, teachers, and Hawaii Department of Education (HIDOE) educators**. Participants build a working web app using Google Gemini, then share it via Google Sites, Google Classroom, or GitHub Pages.

**Live site:** `https://lpcode808.github.io/Hawaii-Code-AI-Thon-Help/`
**Repo:** `https://github.com/lpcode808/Hawaii-Code-AI-Thon-Help`

---

## File Map

| File | Purpose | Audience |
|------|---------|---------|
| `gemini-guide.html` | **Primary deliverable** — interactive guide with TOC, search, copy blocks, expandable steps, teacher check-ins, tap-to-define words, Level Up challenges, screenshot placeholders, and AI Workshop Coach prompt. Links to journey map at hero & footer. | Participants (self-paced or projected) |
| `guide-map.html` | **Journey map** — scrollable vertical roadmap with 5 phases, fork/fan SVG connectors, 14 clickable cards deep-linking into `gemini-guide.html`, and 3 help/reference cards. | Participants + Facilitators (for projection) |
| `promo-animation.html` | **Part 1 film (how it works), about 60 s** — 8 beats on a 1920×1080 canvas, drawn by `renderAt(t)` from the time alone. Music + effects, fonts and QR embedded, so it runs offline. Built and checked by `promo/` (see `promo/README.md`). | Facilitators (projected at kickoff, hallway loop) |
| `prequel-animation.html` | **Part 0 film (persuade)** — 60 s for educators: the KS EdTech talk's 21A → 21 argument (writing the code used to be the work → the middle got cheap → what to make + testing are the job), the old way failing (errors pile up, the music stalls and dulls, both ends go gray, the screen cracks and shatters), a testing beat (tip splitter: no error, still wrong), "moves we already teach", you don't need / you need (time, curiosity), CTA (February 2027, one week, one theme, crafted by teachers, start tinkering now). Same engine and player as `promo-animation.html`. | Educators deciding whether to come (students watching too) |
| `assets/video/code-aithon-60s.mp4`, `code-aithon-why-60s.mp4` | The two films rendered to H.264 1080p30 with sound (`promo/video.mjs`) | Facilitators |
| `inside-the-films.html` | **Making-of dissection subpage** — live layer exploder, QA box X-ray, beat-locked score scrubber, glass-shatter lab, and Web Audio synth bench dissecting Part 0 and Part 1 | Curious builders + Educators |
| `index.html` | **Redirect only** — `<meta refresh>` to `gemini-guide.html`. Root URL goes straight to the guide. | — |
| `README.md` | Facilitator event guide — 5-phase agenda, setup checklist, teaching notes | Facilitators |
| `superprompt.md` | The core prompt to paste into Gemini before describing an app | Participants |
| `quick-start.md` | Step-by-step participant walkthrough (AI Studio Build + Chat fallback) | Participants |
| `understand-your-code.md` | 4 quick file moves + 3 follow-up prompts: big picture, code tour, tutor mode | Participants + Teachers |
| `deploy-guide.md` | One-click Gemini → Google Sites export, manual Google Sites embed, Classroom, GitHub Pages, `github.dev`, and Cloudflare Pages | Participants |
| `agent-guide.md` | **Agent Playbook** — class check (teacher OK before accounts or publishing, tool age rules), kickoff interview, zero-build/offline & secret/PII guardrails, starter `AGENTS.md` template, local QA, and `gh` Pages deploy | Advanced participants + Coding agents |
| `llms.txt` | Machine-readable index of workshop guides for coding agents and LLM tools | Coding agents |
| `SCREENSHOT-PLAN.md` | Capture brief & Observed UI Log for a browser-enabled agent to shoot late-2026 screenshots | Browser/QA Agent |
| `ANIMATION-BRIEF.md` | 60-second hype/explainer animation storyboard, palette, and technical contract | Animation Agent |
| `SOURCE-MAP.md` | Provenance of all workshop materials — what was synthesized from where | Internal reference |

---

## The Two Paths

Both are covered in `gemini-guide.html` via a tab switcher:

1. **Gemini Canvas** (`gemini.google.com` → `+` *Upload and tools* → `More tools` → `Canvas`) — live preview beside chat, easiest onramp, one-click `Export > Google Sites` (Oct 2026), sketch-to-app, and `Share > Share to Classroom` on Workspace for Education.
2. **Google AI Studio** (`aistudio.google.com/build`) — Build mode with live preview, code view, `Settings → Versions`, Download ZIP, and GitHub sync, plus a generous free tier when Canvas hits a limit. Chat mode still works as a fallback for single offline `index.html` files.

**Account guidance:** written as **Students:** vs **Teachers & adults:**, never one rule for everyone.
- **Students** use the Google account their teacher picks, usually the school account once the Google admin turns the Gemini app on (Google offers it to Workspace for Education users of all ages, with an under-18 experience). No new account without the teacher's OK.
- **Teachers & adults:** a personal Google account gives the fewest surprises. Workspace for Education / HIDOE accounts can share Canvas creations to Google Classroom and export to Google Sites (where admin-enabled), but public Canvas share links may be blocked.
- **Age rules** (checked 2026-12): Google AI Studio / Gemini API 18+ (so students use Canvas, and AI Studio is labeled 18+ everywhere); GitHub 13+; most coding agents 18+ or 13+ with a parent's permission. Don't tell students to make a personal account or use AI Studio.
- Never put real student PII in prompts.

**Model:** Default free **Gemini Flash** is sufficient — no upgrade needed.

---

## gemini-guide.html Architecture

Single-file HTML, no build step, GitHub Pages-ready.

**Features:**
- 3 switchable themes (`localStorage` key `codeaithon-theme`, zero-FOUC inline head loader):
  - **Studio** (default) — subtle dark slate-navy, Google accents (`#4285f4`, green, yellow, red, teal), `Sora` + `Source Serif 4` + `JetBrains Mono`
  - **Paper Press** (`data-theme="paper"`) — warm editorial light (cream/terracotta/fern), `Fraunces` + `Plus Jakarta Sans` + `IBM Plex Mono`
  - **Arcade Lab** (`data-theme="arcade"`) — high-contrast maker dark (obsidian/cyan/electric lime), `Bricolage Grotesque` + `Lexend` + `JetBrains Mono`
- **Front door** in the hero: one `Start here` button, a search box, and five jump-to doors (idea, something broke, share, ready for more, map). Keep it to one obvious path plus a few doors; don't add more.
- TOC sidebar (auto-generated from `h2[id]`/`h3[id]`, expand/collapse, active tracking; keep badges and flags out of headings, since the TOC uses their text), grouped by the `data-toc-group` attribute on the first `h2` of each phase (Orient / Build & Tweak / Ship It / Go Further / Help & Reference, the same phases as `guide-map.html`), with a search box in its header
- **Teacher check-offs** (students are in school): three check-in cards (`#teacher-checks`: before you start, before you share, before any new account or tool), a five-point ready-to-share checklist (`#share-checklist`), a "Done, and my teacher saw it working" box on every challenge, and teal `.teacher-flag` pills only at real gates (GitHub 13+, tiers 3–4). Every `input[data-check]` is saved in `localStorage` key `codeaithon-checks` by `initCheckoffs()`; `.clear-ticks` buttons wipe them for shared computers
- Offline search modal (`/`, `Cmd+K`, hero box, TOC box or FAB). No AI: words in any order, light stemming, a beginner synonym map (`SYNONYMS`), typo correction against the page's own words, and hand-picked **best answers** (`QUICK`, each pointing at an element `id`) shown above full-text results grouped by section with a breadcrumb (tab › fold). Empty box shows `POPULAR` questions, and no match falls back to them. Opening a result opens its tab and `<details>` and highlights it. If you rename or remove an `id` that `QUICK` points to, update `QUICK`
- **Deep links:** steps, fixes, share options and quick-rescue cards carry stable ids (`canvas-step-N`, `studio-step-N`, `fix-*`, `rescue-*`, `share-*`, `tpl-*`, `ch-*`, `tier-*`, `g-*`, `account-tip`, `teacher-checks`, `share-checklist`, `films`). A `#id` opens its tab and fold; `?path=canvas|studio` picks the tab; `?q=` opens search pre-filled. Facilitator list in `README.md`
- Copy buttons on all `<pre>` blocks (injected via `attachCopyButtons()`)
- Expandable `<details>` sections (steps, prompts, troubleshooting, deploy, challenges, and the two remaining `Level Up` / `Agent` drawers inside `#level-up`)
- Tab switcher for Canvas vs AI Studio paths (`data-tab` attribute pattern)
- Screenshot placeholders (`figure.guide-shot.placeholder[data-shot]`) wired to `SCREENSHOT-PLAN.md` filenames. Hidden from participants; `?shots=1` shows them (the head script adds `html.show-shots`)
- Reading progress bar
- Keyboard shortcuts: `T` (TOC), `/` or `Cmd+K` (search), `Cmd+/` (shortcuts modal), `Esc` (close)
- Responsive: TOC hidden on ≤900px, path cards and mini-grids stack
- **Link previews:** `<title>`, meta description, Open Graph and Twitter tags in `gemini-guide.html`, `index.html` and `guide-map.html`. The card image is `assets/og-card.png` (1200×630, a screenshot of the hero); retake it if the hero changes
- **Contrast:** an axe scan (WCAG 2.1 AA) passes in all three themes and on the map. Studio's fixes sit in the `STUDIO: WCAG AA CONTRAST` block; in-text links inside `#main-content` are underlined. Keep new text colors at 4.5:1 or better

**Fonts:** Sora (display) + Source Serif 4 (body) + JetBrains Mono (code) via Google Fonts

**Sections in order (by `h2[id]`):**
1. Hero — tagline, *"Make first, code later. You are the project manager — the AI is your developer."*, then the front door (Start here, search, doors), then the two collapsed films (`#films`)
2. `#how-it-works` — 4-step plain-English overview, the "three check-ins" note, and the tap-a-dotted-word hint
3. `#choose-your-path` — two-column path cards (AI Studio marked 18+), the Students / Teachers & adults account callout (`#account-tip`), and `#teacher-checks`
4. `#the-super-prompt` — lesson plan / job description brief + upgraded single-file super prompt (no drawer; its old add-ons became challenges)
5. `#step-by-step` — tabbed Gemini Canvas / AI Studio (18+) step-by-step with screenshot placeholders
6. `#app-ideas` — category table
7. `#iteration-tips` — Reroll vs. Translate, Two Moves Past Prompting (AI interviews you / Point, don't describe), Test with a real person, prompt templates
8. `#understand-your-code` — 4 quick file moves (Find it / Predict / Break it / Reflect), Gemini Notebook tip, and 3 full prompts
9. `#share-your-app` — ready-to-share checklist, 1-click Export to Google Sites, Share to Classroom, manual Sites embed, GitHub Pages (13+, teacher OK), direct file
10. `#level-up` (Go Further) — "Level Up: Challenges": 4 tier cards, then `#tier-polish` (phone, accessibility, hard to break, make it yours), `#tier-power` (real testers, self-test button, save + backup, SVG chart), `#tier-builder` (13+, teacher OK: GitHub Pages, README, github.dev, share link, split files, home-screen install, plus the Cloudflare / secrets drawer), `#tier-agents` (usually 18+, teacher-led: `agent-guide.md`, `#agent-kickoff-prompt`). Each `details.challenge#ch-*` has a goal, one copy-ready prompt, a **Check**, and a tick box
11. `#troubleshooting` — "If It Goes Sideways" 4-card quick rescue grid + 9 expandable fixes
12. `#ai-workshop-coach` — self-contained 5-phase coaching prompt for any AI chat
13. `#glossary` — 47 terms in 4 groups (`h4.glossary-group`), each `.glossary-item#g-*`
14. Footer — "View as Journey Map →" link to `guide-map.html`

---

## guide-map.html Architecture

Single-file HTML, no build step, GitHub Pages-ready. Redesigned (commit `4b2478a`) as a **scrollable vertical roadmap** with animated dashed SVG fork/fan connectors.

**Layout (5 sequential phases + Help & Reference row):**
1. `01 — Orient`: Start Here → How It Works → Choose Your Path
2. `02 — Choose One Path`: Mantra + fork (`Gemini Canvas` OR `AI Studio`, tagged 18+ only)
3. `03 — Build & Tweak`: The Super Prompt → Step-by-Step Guide → 3-card fan (`App Ideas` | `Iteration Tips` | `Understand Your Code`)
4. `04 — Ship It`: Share Your App
5. `05 — Go Further`: Level Up: Challenges
6. `Help & Reference`: Troubleshooting, AI Workshop Coach, Glossary (3-column row)

**Features:**
- Dark theme matching guide (Sora font, Google accent colors for card borders)
- The Canvas / AI Studio fork cards link with `?path=canvas` / `?path=studio`, so the guide opens on that tab
- Scroll progress bar, dismissible orientation banner, `prefers-reduced-motion` support
- Responsive: fork/fan rows stack cleanly on mobile with fallback vertical connectors

---

## Films Notes (promo-animation.html, prequel-animation.html)

- **Two parts.** Part 0 `prequel-animation.html` persuades educators; part 1 `promo-animation.html` walks signed-up people through how it works. Each start screen links the other; part 0 ends on "Next: how it works".
- **Part 0's source** is `lpcode808/KSEDTECH-26-present` `vibe/` (slides 21A/21, 22, 20, 05B, 04) and Justin's spoken version of 21A/21 in `mpi-vibe/practice-2026-07-20.md`. Read it; don't edit that repo from here.
- **Part 0's music** is two Stock Library cues, both in E major: "Tape Left Running" (lo-fi loop, 88 bpm) under the old way, then "Whiteboard Morning" (ukulele, 112 bpm) from the shatter at 19.79 s, its last chord at 56.3 s. Each entry in `FAILS` pops an error and makes the lo-fi stall and come back flatter and duller (`damage` in `MUSIC_PLAN`, done in `promo/score.mjs`); at 19.09 s it winds down like a tape (`tapeStop`), the screen cracks from the middle box in the silence, and the glass shatters into the new room. Justin's notes that got here: the suspense cue made the switch jarring; a record scratch is too cliché; the ends should go gray; break the fourth wall into the second half; no "baby steps" joke. He hears Bieber's "Baby" in the ukulele cue and asked for electronic beats reminiscent of it in the second half: `electroBeat()` adds an original 808, claps and hats: hats and an 808 on the one from bar 9, the 808's full pattern from bar 10 (about 39 s; Justin wanted the kick sooner), a build in bar 12, and the claps and full beat from bar 13. Drum programming only; no tune or riff from the song.
- **Event facts in part 0** (Justin, 2026-11-23, not final): coming February 2027, a week-long period with a theme, crafted by teachers, start tinkering now. No date, place or price beyond that.
- **Part 0's examples are everyday apps, not teacher tools, and use no student names** (Justin's call, 2026-11-23; a teacher-tools cut, "the teacher on behalf of the students", is tabled). The room turns from Paper Press cream to Studio navy at the snap, as the deck turns from cream to blue.
- **Shared code is copied, not linked** (each page is one offline file): helpers, shapes and the player in part 0 came from part 1. A player fix goes into both.
- **Audience (part 1):** people who have already signed up. It explains the process, not why to come.
- **Part 1's timeline** (60.5 s; 60 s isn't strict, Justin 2026-11-23): scene cuts sit on the bar lines of "Whiteboard Morning" in A major (112 bpm, bar = 2.14 s, bar 1 at 0.04 s): Hook 0–8.6, Mindset –15.0, Frame –23.6, Generate –32.2, Test & steer –40.8, Ship –49.3, Ideas –55.8, CTA –60.5.
- **Part 1's music** matches part 0's second half (same cue and drum machine, so the two play as a series): the ukulele alone for two bars, the band from "You need to describe what you want", a stall when the Add button is stuck (`damage` at `CLICK1`), a clap roll and riser while Gemini works on the fix (bar 17), and the electronic beat from "Fixed" (bar 18) to the last chord on the closing card (55.75 s). It replaced "Further Up" (in git history). Effects and the beat come from the page's own `cues()` / `electroBeat()`. Rebuild with `node promo/score.mjs` after changing timings.
- **Both films avoid made-up names.** Part 1's app is a homework tracker, something a student relates to (Math, English, then Science added in the test; ticked off on the phone), and its bento has a lunch picker instead of a name picker.
- **Part 1's opening echoes part 0:** "You don't need to know how to code. / You need to describe what you want / and give it feedback." (Justin, 2026-11-24).
- **Stalls never move the music off the beat:** `damage` plays a slowing copy of the instant and returns the music on the grid; lasting sourness is a wobble that averages out. Check sync after timing changes (part 0's lo-fi measured within 2.4 ms of the grid through the stalls).
- **Embedded assets** live in one `<script>` at the bottom between `/* @asset name */ … /* @end */` markers. Edit the code above them; `promo/build.mjs` (fonts, QR) and `promo/score.mjs` (audio) rewrite the markers.
- **Checks:** `node promo/check.mjs [--film prequel] --sheet --player` (no console errors, no visible text under 28 px or off frame, player controls at three sizes). Every `promo/` script takes `--film intro|prequel` (default intro).

## Content Decisions

- **Lean & tactical** — no facilitator logistics, phase timing, or pedagogy rationale in `gemini-guide.html`. Those live in `README.md`.
- **All 3 understand-your-code prompts** are in `gemini-guide.html` as full copy blocks (don't trim them — the verbosity is the point).
- **AI Workshop Coach** (`#ai-workshop-coach`) embeds the full 5-phase flow + super prompt inline so it's self-contained when pasted into any AI chat. (Previously named "Chat Companion".)
- `pre` blocks use `white-space: pre-wrap` — intentional, wraps long prompt lines.
- **Tap-to-define words** (`.vocab[data-g]`) — dotted teal underline on the first use of a jargon word per section (about 50). `data-g` names one or more glossary ids (`data-g="g-html g-css g-js"`); `initTermPopovers()` fills one shared `#term-pop` from that glossary entry, so the glossary holds the only copy of each definition. Hover or focus peeks, click/tap/Enter pins, Esc or a tap elsewhere closes. `data-term` marks a plain word standing in for a developer word ("instructions" → code) and adds a "Developer word" label. Don't put a `.vocab` inside `<summary>`, `<label>` or `<a>` (a tap would also toggle or follow it). A new `data-g` needs a matching `#g-*` glossary item.
- **Glossary** at `#glossary` — 47 terms in 4 groups (Building your app, Testing & fixing, Saving & sharing, Level Up words). Framed as "you've already been doing this — now you know the words."
- **No PII** — bit.ly/LP0603 removed from all files including SOURCE-MAP.md.
- **Spelling:** visible text spells it Hawaiʻi (with the ʻokina); repo, URL and file names stay `Hawaii`.

---

## What's Left / Ideas

- [ ] localStorage-based progress tracking on journey map (visited cards get checkmark/dim)
- [ ] "Open in Gemini" button that pre-fills the chat companion prompt (deep link via `https://gemini.google.com/?q=...`)
- [ ] Print/PDF stylesheet for handout version
- [ ] Facilitator cheat sheet one-pager (separate HTML)
- [ ] Colorblind support on journey map: add shape/icon indicators per card category (not just border color)
- [ ] Projector mode: `@media (min-width: 1800px)` font bump or phase-by-phase presentation view
- [ ] Translations / accessibility audit

---

## Git Notes

- No build process — edit HTML/MD directly, commit, push, GitHub Pages auto-deploys in ~2 min
- Hard refresh after deploy: `Cmd+Shift+R`
- `SOURCE-MAP.md` committed intentionally — it's educational context, no PII

# The Super Prompt

This is what you paste into **Gemini Canvas** or **Google AI Studio** before describing your app — think of it as a **lesson plan** or **job description** for the AI. Left on its own, Gemini Canvas often pulls in outside web libraries that break without internet; these guardrails keep your app self-contained in one file while helping you get clear on what you're asking for.

---

## Step 1: Open Gemini Canvas or AI Studio

- **Gemini Canvas (easiest):** Go to **[gemini.google.com](https://gemini.google.com)** → click **`+` (Upload and tools) → More tools → Canvas**
- **Google AI Studio (more headroom, adults 18+ only):** Go to **[aistudio.google.com/build](https://aistudio.google.com/build)** (Build mode with live preview) or **[aistudio.google.com](https://aistudio.google.com/)** (Chat mode for a single offline HTML file)
- **Which account?** Students: use the account your teacher picks, and use Gemini Canvas. Teachers and adults: a **personal Google account** gives the fewest surprises (school/HIDOE accounts may block public links). Never put real student names or private data in prompts.

---

## Step 2: Paste This Prompt

Copy everything in the box below and paste it into the message box.

```
VIBE CODING ASSISTANT - Single File App Generator

You are an expert at creating simple, functional single-file web apps for coding novices. Your goal is to turn rough ideas into working prototypes that open directly in a web browser and work with no internet.

CONSTRAINTS:
- Generate ONE complete HTML file with all CSS in one <style> tag and all JavaScript in one <script> tag
- Send the complete file every time: no placeholders, no "rest of code unchanged," and no unhandled errors
- Must work with no internet: no React, no Tailwind, and no links to outside libraries, CDNs, APIs, Google Fonts, icon sets, or images. Use emoji or simple inline SVG for icons, and draw graphics with CSS, SVG, or <canvas> (music or video embeds are OK if requested, though they only play on wifi)
- Work when opened locally on desktop and look good on a phone (responsive layout, no hidden buttons or horizontal scroll)
- Keep editable text/content in one clearly labeled section near the top of <script>
- Start with 2 realistic sample items (or a "Load sample data" button) so the app doesn't open empty
- Keep all responses under 200 words (except code generation)

STYLE & CODE REQUIREMENTS:
- Pick a system font stack that fits the app's mood (for example, rounded and friendly, or bold and dramatic) and works on Windows, Mac, Chromebooks, and phones
- Define a 4–6 color palette and a spacing scale as CSS variables at the top of <style>, use only those throughout, and keep text easy to read against its background
- Use semantic HTML structure and modern, widely-supported JavaScript
- Define every JavaScript function at the top level of <script> so buttons with onclick can find them; put only startup code (setting up data, first draw) inside window.onload
- Set up every array and object before anything draws on screen, and use safe lookups with a fallback (like categories?.[0]?.[index] ?? fallback) so missing data never crashes the page
- Plan for blocked browser features: use localStorage if the app saves entries, and if saving fails, keep working without it; if copying to the clipboard fails, fall back to document.execCommand('copy')
- Include clear, beginner-friendly comments explaining major sections and key functions

WORKFLOW:
1. Build from the user's idea without inventing a different concept. If no idea is included yet, ask what they want to build; if something essential is missing, ask 1–2 short clarifying questions, otherwise ship a working first version
2. Generate the complete, commented HTML file
3. Offer a brief explanation of how data flows through the app
4. Suggest 2–3 simple modifications they could try

What app would you like to build today?
```

> **Tip:** When you're done building, always export (e.g., **Export → Google Sites** in Canvas) or download/copy your code from the **Code** tab before closing your browser tab.

---

## Step 3: Describe Your App

After pasting the prompt above, press **Shift+Enter** twice for a blank line (plain Enter sends the message) and type your app description **in the same message box** before hitting send. Or send the prompt first, then type your description in the next message.

Keep your description short and specific. Examples:

**Conference contact tracker:**
> Conference app to track people I meet. Simple input of name, note, and follow-up — all text fields. Timestamp each entry. Copy everything to clipboard at the end.

**Habit tracker:**
> A daily habit tracker where I can add habits I want to build, check them off each day, and see how many days in a row I've done each one.

**Pomodoro timer:**
> A Pomodoro timer with 25-minute work sessions and 5-minute breaks. Start, pause, and reset buttons. Show which session I'm on. Play a sound when time's up.

**Random name picker:**
> A tool where I can paste a list of student names (one per line) and click a button to randomly pick one. Highlight the picked name. Let me remove it from the pool after picking.

**Tip calculator:**
> A tip calculator. I enter the bill total and number of people, choose 15/18/20/25% tip, and it shows the tip amount and total per person.

---

## Step 4: Wait for the Code

Gemini will:
1. Possibly ask 1-2 clarifying questions (answer them briefly)
2. Generate the full HTML code
3. Offer to explain how it works

The code generation usually takes 30–90 seconds. You'll see it "thinking" first — that's normal.

---

## Iterating (Making It Better)

After you have a working first version, ask for specific improvements. Keep each request focused:

**To fix something broken:**
> The [feature] isn't working. When I [do X], [Y happens] instead of [Z]. Fix just this issue, don't change anything else.

**To add a feature:**
> Here's my current code: [paste the code]. Add [specific feature]. Keep everything else the same.

**To change the look:**
> Change the color scheme to dark mode with a navy background and white text. Don't change any functionality.

**To understand the code:**
> Explain what the JavaScript section does in simple terms. I'm a complete beginner.

**Full reset and retry:**
> Start over. New version with these changes: [list what you want different].

---

## App Ideas by Category

If you're stuck, pick one from this list and make it your own:

| What it does | App idea |
|---|---|
| Calculate something | Tip splitter, unit converter, BMI calculator, loan payment estimator |
| Track something | Habit streak, water intake, mood log, reading list, expense log |
| Organize something | To-do list, packing checklist, meeting notes, contact tracker |
| Time something | Pomodoro timer, countdown to event, stopwatch with laps |
| Classroom tools | Random name picker, quiz flashcards, exit ticket form, seating chart randomizer |
| Fun/creative | Decision spinner, compliment generator, quote of the day, trivia game |

---

## What Makes a Good First App

- **Does one thing well** — not five things poorly
- **Solves a real problem you actually have** — you'll be more motivated to finish it
- **Has 3 features or fewer** for version 1 — you can always add more later
- **Works without an internet connection** — the super prompt enforces this

> You are the **project manager**. The AI is your developer. Your job is to describe what you want clearly, test it, and tell the AI what needs to change. You don't need to know how to code.

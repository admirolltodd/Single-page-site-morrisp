# Archornaut — Corsair Edition

One file, `index.html` (176 KB, photos included). No build step, no dependencies,
no framework. Upload it anywhere that serves static files and it works.

This is the merged version: Chello May's language system and pricing tiers, the
calculator and ownership argument from the first draft, and every piece of motion
kept intact.

---

## Still to fill in — only two things

| # | What | Where |
|---|------|-------|
| 1 | **Your name** | `CONFIG.FOUNDER_NAME` — currently renders `[FOUNDER NAME]` in 40px type on the page |
| 2 | **Confirm the inbox** | `CONFIG.CONTACT_EMAIL` — set to `hello@archornaut.com`; make sure it exists |

Both are in the `CONFIG` block at the top of the `<script>` near the bottom of
the file. Optional third: `CONFIG.FORM_ENDPOINT`, see below.

Settled this round: the name is **Archornaut** (with the R, matching
`archornaut.com` / `archornaut.dev`), the floor is **$5,000**, and the page leads
with **process** pain rather than subscription pain.

---

## What's on the page

| Section | Origin |
|---|---|
| Boot sequence → hero — `cee@archornaut:~$`, "We board the problem… clean code in our wake" | Her words, kept motion |
| 01 **The wreck** — spreadsheets/email chains/paper forms collapse into one system | Reframed to process pain |
| 02 **The ledger** — interactive cost calculator | First draft, now dual-axis |
| 03 **The hold** — eight capability cards, 3D tilt | First draft |
| 04 **The watches** — Chart the waters / Take the deck / Hand off the haul | Hers, near-verbatim |
| 05 **Articles of agreement** — three tiers + four terms | Hers, plus ownership terms |
| 06 **The crew** — both founders with portraits | New |
| 07 **Questions** — seven, including "Why won't you get on a call?" | First draft, updated |
| 08 **Signal us** — "No calls. No pitch deck." + working form | Her headline, my form |

**The Log** (recent crossings) is built and **hidden**, because you confirmed
those three entries weren't real work. Fill `CASE_STUDIES` in the script and the
section appears, numbered and styled:

```js
var CASE_STUDIES = [
  { client:'Reyes Mechanical', sector:'Field service',
    problem:'…', approach:'…', result:'…' }
];
```

Leave it empty until a crossing actually ships. It's the only thing on the page
that could cost you a deal if a prospect asks a follow-up question.

### The calculator now counts both costs

It was subscription-only; it now measures the process pain too, which is what the
page leads with. Six dials → subscription rent, lost hours, total annual bleed,
breakeven, five-year figure.

Defaults: 12 people, 7 tools at $18/seat, 14 hours a week lost at $38/hr →
**$18,144 rent + $27,664 hours = $45,808 a year**, and an $18,000 build pays for
itself in **5 months**. The lost-hours half does most of the persuading, which is
why it's there.

The disclaimer under it is deliberate — it says the output is an estimate from
their own inputs, not a quote. Keep it. It makes the number more credible, and it
keeps you clear of implying a price before scoping.

---

## Theme: light middle, dark bookends

Dark hero → light body (wreck, ledger, hold, watches) → **dark Articles** →
light crew and questions → dark signal + footer.

The reasoning: your buyer is a contractor or a clinic manager, and an all-dark
terminal-styled site reads "for developers." The calm middle borrows her
treatment; the dark bands are where the logo lives and where the money
conversation happens.

It's implemented as **token overrides**, not a rewrite. `:root` holds the dark
values; `.band-light` re-declares the same variable names with warm off-white and
a rust accent (rust rather than the brand orange, because `#f4761b` on white fails
text contrast). Every component reads the variables, so nothing knows which band
it's in.

**To go back to all-dark:** delete the `.band-light` rule block in section 00 of
the CSS. That's the whole change.

---

## The photos

All three are embedded as base64 WebP — the file stays self-contained, and there
are no extra network requests. Total added: 57 KB.

- **Both portraits** — cropped square, circular mask, matching ring. Your
  headshot is cropped to exclude the college logo, since it implied an
  affiliation that isn't yours. Slight desaturation unifies a studio-white shot
  with a warm ambient one; hover restores full colour.
- **The presenting shot** — used small (238 px, its native size) in the crew
  section. **It's only 238×468 in the original**, so it would visibly pixelate if
  used any larger. If you have the full-resolution version, send it and I'll
  give it a proper wide band.

To swap any photo: replace the `data:image/webp;base64,…` string in the matching
`<img>`. Any tool that outputs a data URI works.

---

## The contact form

Validates inline (required fields, real email check, honeypot that silently eats
bots), then either:

- **`FORM_ENDPOINT` empty (default):** opens the visitor's mail client with the
  signal pre-formatted. No backend needed, but you get no record of briefs that
  don't get sent.
- **`FORM_ENDPOINT` set to a URL:** POSTs JSON and confirms inline. This is what
  you want in production — any form service accepting a JSON POST works.

Set it before you spend money on traffic. The mailto path is a safety net, not
lead capture.

---

## Sending this to people

**Host it.** Drag the folder onto Netlify Drop (netlify.com/drop) — no account,
live HTTPS URL in about thirty seconds — then point `archornaut.com` at it.

If you email the file instead, tell recipients to **download and open it in a
browser**. Preview panes (Gmail, Drive, Slack, Teams) strip `<script>`, so they'd
see the static fallback: the full page, correct numbers, no animation, plus an
orange bar explaining why. That's by design now — it used to render as a black
screen with just the logo.

---

## Verified this build

Chromium, 390 / 600 / 768 / 900 / 1000 / 1100 / 1280 / 1440 / 1920 px:

- No horizontal or heading overflow at any width; no console errors
- Calculator correct at defaults and after changing dials
- Boot sequence runs and self-dismisses (3 lines by 420 ms, 5 by 900 ms, gone by 4 s)
- Headline decode resolves `+%1\#` → `wake.`
- Terminal types 171 characters; wreck chips scatter then collapse
- Card tilt, process-line fill (0% → 55% → 100%), counters, accordion, honeypot
- Both spellings checked: 8 uses of "Archornaut", zero stale "Archonaut", no stale `$2,000`
- All three photos decode at full size when scrolled into view

---

## Accessibility, SEO, and what's left

Present: semantic landmarks, skip link, one `<h1>`, keyboard operable, visible
focus rings, `aria-expanded`/`aria-current`, live region on form status, full
`prefers-reduced-motion` support, alt text on all photos, explicit image
dimensions (no layout shift), lazy loading, canonical, Open Graph, Twitter cards,
and JSON-LD for `ProfessionalService`, `Service` ($5,000 minimum) and `FAQPage`.

**Outstanding from your build checklist:**

1. `robots.txt` and `sitemap.xml` — trivial, needs the live domain
2. Google Search Console + Bing verification
3. Privacy policy and terms pages — the footer has no legal links because those
   pages don't exist yet
4. A real 1200×630 `og.png` for social sharing (the meta tag points at one)
5. Security headers (`Content-Security-Policy`, `X-Content-Type-Options`,
   `Referrer-Policy`) — a `_headers` file or your host's config
6. The Canva files still say "Archonaut" — worth fixing before anything is printed

---

## Editing later

CSS is one `<style>` block in numbered sections (`00 TOKENS` → `18 REDUCED
MOTION`). All colour, type and spacing values are custom properties in `:root`.

Three things worth knowing:

- Headings are sized in **container query units** (`cqw`), not `vw`, so they scale
  to their column rather than the window. Change a grid track and the heading
  resizes with it.
- The wreck chips are positioned in `cqw`/`cqh` against the stage, with an
  `--sx`/`--sy` scale that tightens the spread on phones. New chip needs `--x`,
  `--y`, `--r` and `--i` (stagger index).
- Every animated start state is scoped to `html.js`, set by a one-line script in
  `<head>`. That's what makes the no-JavaScript fallback work — don't remove it.

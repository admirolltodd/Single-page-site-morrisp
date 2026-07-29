# Archonaut — single-file marketing site

One file, `index.html`. No build step, no dependencies, no framework. Upload it
anywhere that serves static files and it works.

The whole site is one page with nine sections, built around the pitch you
described: one custom system instead of a stack of subscriptions, built once,
deployed on the client's own infrastructure, handed over, done.

---

## Before you launch — the placeholder checklist

Everything you need to edit is in the `CONFIG` block at the top of the `<script>`
tag near the bottom of the file. Search the file for `TODO:` to find them all.

| # | What | Where | Currently |
|---|------|-------|-----------|
| 1 | **Contact email** | `CONFIG.CONTACT_EMAIL` | `hello@archonaut.io` — a placeholder, not a real inbox |
| 2 | **Domain** | `CONFIG.SITE_URL`, plus `<link rel="canonical">`, `og:url`, and the three `https://archonaut.io/` values in the JSON-LD block | `https://archonaut.io` |
| 3 | **Your name** | `CONFIG.FOUNDER_NAME` | `[FOUNDER NAME]` — renders literally on the page until you change it |
| 4 | **Registered entity** | `CONFIG.LEGAL_ENTITY` | `Morris P. & Co.` — confirm once the entity is registered |
| 5 | **Form endpoint** | `CONFIG.FORM_ENDPOINT` | empty — see "The contact form" below |
| 6 | **Case studies** | `CASE_STUDIES` array | empty — see "The Archive section" below |
| 7 | **Social share image** | `og:image` meta tag | points at `/og.png`, which does not exist yet. Make a 1200×630 image |
| 8 | **Both founder bios** | `#crew` section | written as placeholders from what you told me — read them and make them true |

Item 3 is the one that will embarrass you if you forget it: the page will
literally display `[FOUNDER NAME]` in 40px type.

### A note on the bios

I wrote the two crew bios by splitting the work the way a two-person studio
usually splits it — one person leading discovery and architecture, the other
leading build and handover. **I made that split up.** You and Chello should read
those two paragraphs and swap them around or rewrite them so they describe what
you each actually do. The HTML has comments marking both.

---

## The contact form

The form validates properly (required fields, real email check, a honeypot field
that silently swallows bots) and then does one of two things:

- **`CONFIG.FORM_ENDPOINT` empty (default):** it opens the visitor's email client
  with the whole brief pre-formatted in the body. Works with zero backend, but
  it depends on the visitor having a mail client configured, and you get no
  record of briefs that don't get sent.
- **`CONFIG.FORM_ENDPOINT` set to a URL:** it POSTs the brief as JSON and shows a
  success message inline. This is what you want in production. Any form service
  that accepts a JSON POST works — set the URL and nothing else needs changing.

Set the endpoint before you spend money driving traffic here. The mailto
fallback is a safety net, not a lead-capture strategy.

---

## The Archive section

Your build checklist calls for at least seven case studies at launch. The
section is built and styled, and it is **hidden by default** because the
`CASE_STUDIES` array is empty.

Fill the array and the section appears, populated and numbered:

```js
var CASE_STUDIES = [
  {
    client:   'Reyes Mechanical',
    sector:   'Field service',
    problem:  'Six tools, none of them talking to each other.',
    approach: 'One dispatch and invoicing system, migrated from their old CRM.',
    result:   'Killed $1,400/mo in subscriptions.'
  }
];
```

I deliberately did not write filler case studies for you. Invented client work
on a real site is the kind of thing that ends an engagement badly if a
prospect checks — and it would also be the only dishonest thing on an otherwise
very honest page. Leave it hidden until the first build ships.

For the same reason there is no testimonials section and no "trusted by" logo
row. Add them when they're real.

---

## What's on the page

| Section | What it does |
|---|---|
| Hero | Headline with a decode animation on "renting", live-typing terminal panel, interactive dot-field background |
| Ticker | Scrolling list of the industries the model fits |
| 01 The stack tax | Twelve scattered vendor chips collapse into one Archonaut block when scrolled into view. Replayable |
| 02 The ledger | Interactive calculator: seats × tools × cost vs. a one-time build, with breakeven and five-year totals |
| 03 What we build | Eight capability cards with 3D tilt on hover |
| 04 How we work | Four-phase timeline with a line that draws itself as you scroll |
| 05 Terms of engagement | The $2,000 floor, ownership, fixed pricing, paid-support-only, security, NDA |
| 06 Archive | Case studies — hidden until you fill the array |
| 07 The crew | Two founders |
| 08 FAQ | Eight questions, accordion, also emitted as FAQ structured data for search |
| 09 Hail us | Contact form and details |

### The calculator is the sales tool

It's the section I'd point people at. It takes their own numbers and shows them
the five-year figure, which is the number nobody ever adds up. Defaults are 12
people × 7 tools × $18/seat = $1,512/mo, which is $90,720 over five years.

The disclaimer under it is deliberate and I'd leave it in — it says the output is
an estimate from their inputs and not a quote. It makes the number *more*
persuasive, because it's obviously not a sales trick, and it keeps you clear of
implying a fixed price before scoping.

---

## Deliberate choices you might want to revisit

- **No subscription-tool brand names.** The chips say "CRM", "Invoicing" and so
  on rather than naming real vendors. Naming them would be punchier but invites
  trademark complaints on a page whose whole pitch is replacing them.
- **Support framed as a separate paid agreement, stated on the homepage.** You
  said you don't want to provide service after the fact unless paid. I've put
  that in Terms and in the FAQ rather than burying it, because finding out late
  is what makes clients angry. The FAQ does commit you to fixing defects against
  spec under warranty — that's normal and you'd be asked for it anyway, but it's
  a commitment, so read it.
- **"Two people. That's the feature."** The crew section leans into being small
  rather than hiding it, and the FAQ answers "what if you disappear" head-on.
  A prospect will think it; better to answer first.
- **Claims kept to your model, not a track record.** No client counts, no years
  in business, no "trusted by". Every number on the page is either a fact about
  your offer ($2,000 floor, 100% handover) or computed live from visitor input.

---

## Accessibility and SEO

Both were on your build checklist, so:

- Semantic landmarks, skip link, one `<h1>`, ordered heading hierarchy
- Keyboard operable throughout; visible focus rings; `aria-expanded` on the
  accordion and menu; `aria-current` on nav; live regions on the form status
- `prefers-reduced-motion` fully honoured — boot sequence skipped, canvas off,
  scramble off, cursor glow off, all reveals shown immediately
- Title, meta description, canonical, Open Graph and Twitter cards
- JSON-LD for `ProfessionalService`, `Service` (with the $2,000 minimum) and
  `FAQPage`
- No layout shift from images; no external JavaScript

**Still to do from your checklist:** `robots.txt` and `sitemap.xml` (trivial, but
they need the real domain first), Search Console and Bing verification, and a
privacy policy and terms page. The footer has no legal links yet because those
pages don't exist — add them when they do.

---

## Fonts

The page loads Jost, Archivo and JetBrains Mono from Google Fonts. Jost was
chosen because it closely matches the geometry of the wordmark in your logo
concepts, and JetBrains Mono because the terminal styling runs throughout.

There's a full fallback stack, so the page is perfectly readable if the fonts
don't load. If you'd rather have zero external requests — reasonable for a studio
selling self-hosted software, and it removes a third-party dependency from a page
that otherwise has none — download the three families, base64 them into
`@font-face` rules, and delete the two `<link>` tags.

---

## Deploying

It's one static file. Any of these work:

- **Netlify / Vercel / Cloudflare Pages:** drag the folder in, point your domain
  at it, done. All three give you HTTPS automatically.
- **GitHub Pages:** push to a repo, enable Pages, set a custom domain.
- **Any host with a web root:** upload `index.html`.

After it's live: set the DNS records, confirm HTTPS, submit the sitemap, and add
security headers (`Content-Security-Policy`, `X-Content-Type-Options`,
`Referrer-Policy`) — your host's config or a `_headers` file handles those.

---

## Editing it later

The CSS is in one `<style>` block, organised into numbered sections (`00 TOKENS`
through `17 REDUCED MOTION`). All colour, type and spacing values are CSS custom
properties in `:root` at the top — change `--ember` and the entire site
re-themes.

Two things worth knowing if you edit the layout:

- Headings are sized in **container query units** (`cqw`), not `vw`, so they
  scale to the column they sit in rather than the window. If you change a grid
  column's width, the heading inside it resizes to match automatically.
- The vendor chips in section 01 are positioned in `cqw`/`cqh` against the stage,
  with an `--sx`/`--sy` scale factor that tightens the spread on phones. If you
  add a chip, give it `--x`, `--y`, `--r` and `--i` (the stagger index).

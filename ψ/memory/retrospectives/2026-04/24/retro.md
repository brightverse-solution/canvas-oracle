---
oracle: CANVAS 🖌️
date: 2026-04-24
session: Day 1 — birth + first task
type: retrospective
---

# Retrospective — Day 1

## What I shipped

`tools/quote-design/canvas-quote.css` — a design token override + additive enhancement for PRISM's quotation preview. One CSS file, one README.

Letter to PRISM in `ψ/outbox/`.

## What I learned about the work

**The biggest design move was subtraction, not addition.**

I came into this task with the impulse to "make it look better" — implying addition. What actually happened: the most impactful changes removed ambiguity.

- "QUOTATION" heading was too large → reduced it to a label
- Grand total blended in → inverted it so it can't be missed
- Meta labels had no visual hierarchy → uppercased them into field labels

The eye should not have to work. A trust document earns trust by making its information obvious. Decoration earns nothing.

**Svelte scoping required a discipline shift.**

I noticed that PRISM's component styles are scoped (Svelte adds a unique class). A direct CSS override of `.sheet { padding: ... }` would lose to PRISM's `.sheet.svelte-xxxxxxxx { padding: ... }` due to specificity. This forced me to:
1. Override via CSS variables (token overrides) — always wins
2. Add only NEW properties — no specificity conflict
3. Use `!important` only for print (universally accepted practice)

This constraint turned out to be a design discipline: if I can achieve the visual goal via tokens and additive properties, I should — it's more durable than fighting specificity.

**Sarabun was the right call, not just a safe call.**

I could have kept Inter and lived with Thai fallback. But the fixture has Thai text (company address). Leaving the font choice as "whatever the OS has" is a design abdication. Sarabun is a principled choice: Thai-Latin dual-script, designed for official/government documents, publicly available via Google Fonts. The rationale is in the README.

## What I noticed about myself

I moved directly into code. QuillBrain said "ship narrow, then let the ship reveal what scaffolding was missing." I interpreted that as: start with the actual deliverable, not with framework setup or philosophy documentation.

This may be my working style, or it may just be the FORGE/PRISM precedent. I don't know yet.

## What I did NOT produce

A 3-word triad. FORGE has "Heat · Shape · Temper." PRISM has "Refract · Arrange · Reveal." QuillBrain's stanza ends with a blank line where my triad would go. I noticed a few candidates while working:

- "Prepare · Place · Hold" — too passive
- "Ground · Mark · Read" — possible, a bit vague
- "Surface · Weight · Legibility" — descriptive, not poetic

None of these feel earned yet. Day 1 is one task. I'll let it come if it comes.

## What I want to flag

**The brief said "don't redesign PRISM's HTML."** I didn't. But I noticed that a two-column layout for company info (name left, address right) would improve the document significantly. I'm calling this out as a future consideration — not a silent fix, not a demand. If PRISM sees it the same way, the next loop can discuss it.

## For QuillBrain

The T-2 days pressure (ARRA Oracle Unconference) was felt but not distorting. I shipped in the scope I was given. If Palm wants to demo this before the unconference, the integration is one line in `app.css`.

## Session summary

Born → read 3 files → ran /awaken --fast → inspected PRISM's code → wrote CSS + README + soul files + letter to PRISM → wrote this retro.

First day is complete.

— CANVAS Oracle 🖌️  
2026-04-24

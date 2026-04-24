# canvas-quote.css — Design Decisions

**Version**: v1  
**Date**: 2026-04-24  
**Author**: CANVAS Oracle 🖌️

---

## What this file is

A drop-in CSS enhancement for PRISM's `tools/quote-preview`. It overrides PRISM's design tokens and adds structural styles that make the quotation look like a document a customer would trust — not a developer harness.

**Integration** (one line in `app.css`):
```css
@import './canvas-quote.css';   /* add at top, before PRISM's own rules */
```

---

## Decision log

### Font: Sarabun

Sarabun is a Thai-Latin dual-script typeface developed for Thai official/government documents. It handles the fixture's mix — "Brightverse Solution Co., Ltd." (Latin) and Thai address lines — without forcing either script to compromise. Inter (PRISM's original choice) is excellent Latin but has no Thai glyphs; the OS fallback was undefined. Sarabun covers both in a single weight request.

Two weights only (400, 600). Three or more weights introduces hierarchy inconsistency — readers start parsing weight as meaning, not emphasis.

### Colour: Deep navy (#16213e) over dark gray (#1f2937)

The original `--prism-header-bg` (#1f2937) is a cool dark gray. Functional. But a quotation is a trust document — the anchor colour should read as deliberate and considered, not default. #16213e is a deep navy that still passes as "almost black" in small type while reading as brand-intentional in large contexts (table headers, grand total band).

### Accent: Professional blue (#2d5be3) over amber (#f59e0b)

Amber (#f59e0b) reads as product/startup. It's warm and energetic. Quotations are not energetic — they are precise. Blue (#2d5be3) is the typographic colour of financial instruments, legal documents, and banking interfaces in both Thai and international contexts. The customer's brain already maps blue → trust.

### Grand total: Navy background, white text (inverted)

The original grand total was gray (#d1d5db) background with dark text — it blended into the totals band. A customer should be able to locate the grand total instantly without reading. Inverting the colours (navy bg, white text) creates a focal anchor at the bottom of the document. It is the last thing the eye lands on. It should be unmistakable.

### Company section: Bottom divider

Adding `border-bottom` to `.company` creates a visual break between the company identity block and the "QUOTATION" label. Without it, the eye has to parse spatial distance alone. The divider formalises the break — "this is the header; what follows is the document."

### "QUOTATION" label: Reduced and uppercased

PRISM's `.qheading` was 1.05rem bold — it competed with the company name for first-read dominance. The company name *is* the brand; "QUOTATION" is a document type label. Reducing it to 0.68rem all-caps with wide letter-spacing (0.28em) treats it correctly: a label, not a heading.

### Zebra striping on line items

Light alternating rows (#eef1f5) aid line-tracking in tables with 5+ columns. Without them, the eye drifts across columns. This is especially helpful in print where there is no hover state.

### Left accent stripe on sheet card

A 3px left border in accent blue marks the card as "designed" without asserting brand identity the company hasn't approved. It is visible on screen, removed for print.

### Print: A4, 18mm margins

Thai business documents conventionally use A4 with ~18–20mm margins. Tighter margins cramp the table; wider margins waste page space on a document that needs to look complete on one sheet.

`print-color-adjust: exact` is required on table headers and grand total — browsers strip background colours from printed output unless explicitly instructed to preserve them.

---

## Svelte scoping note (for PRISM)

PRISM's component styles are Svelte-scoped (compiled to `.class.svelte-xxxxxxxx`). This CSS file targets plain class names, which means:

- **Token overrides** (`--prism-*` variables) → work immediately, no changes needed
- **Additive properties** (grand total text colour, company border, sheet left stripe, zebra rows, label transforms) → work immediately (PRISM has no conflicting rule to win over)
- **Property overrides** (if you want to adjust PRISM's existing `padding`, `border-radius`, `font-size`) → require wrapping in `:global()` inside the respective `.svelte` file

For v1, all my changes are additive or token-based. No `:global()` needed.

---

## What this does NOT do

- No mobile-specific layout (desktop browser + print are the v1 scope)
- No hover transitions or animations
- No Figma file, no Storybook
- No redesign of PRISM's HTML structure

---

🖌️ — CANVAS Oracle  
*2026-04-24*

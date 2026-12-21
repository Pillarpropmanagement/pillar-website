---
version: 1
name: Pillar Property Management
description: The visual language of pillarpropmanagement.com. A quiet, editorial, Berkshires look: deep slate-green and warm paper surfaces, a single brass accent, a refined serif for headings and a clean sans for reading. It should feel like a trusted local firm, not a tech startup.

colors:
  green: "#2b4854"        # brand slate-green: header, dark sections, headings on light
  green-2: "#3a5d6b"
  green-deep: "#1d323b"   # hero gradient end, text on brass buttons
  brass: "#d7caa1"        # the one accent: primary buttons, highlights on dark
  brass-light: "#e8dfc2"  # brass hover
  brass-dark: "#8a7841"   # brass used as text on light backgrounds
  ink: "#1a272d"          # body text
  muted: "#56666d"        # secondary text
  line: "#e2ded3"         # hairline dividers
  cream: "#f6f2ea"        # tinted section background
  paper: "#fbf9f5"        # page background
  white: "#ffffff"

typography:
  serif: Newsreader (self-hosted in /fonts), fallback Iowan Old Style, Georgia
  sans: Instrument Sans (self-hosted in /fonts), fallback system sans
  h1: { font: serif, size: "clamp(2.6rem, 6vw, 4.6rem)", weight: 400, lineHeight: 1.02, letterSpacing: "-0.025em", maxWidth: 13ch, desktop size up to 5.4rem }
  h2: { font: serif, size: "clamp(2.1rem, 4vw, 3.3rem)", weight: 400, lineHeight: 1.06, letterSpacing: "-0.025em", maxWidth: 22ch }
  h3: { font: serif, size: 1.35rem, weight: 500, lineHeight: 1.2 }
  body: { font: sans, size: 17px, lineHeight: 1.6 }
  lead: { font: sans, size: "1.1-1.25rem", maxWidth: 54-58ch, color: muted }
  place-line: { font: serif, style: italic, size: 1.15rem, color: brass }  # replaces uppercase eyebrows
  price: { font: serif, size: 1.9rem, weight: 500, numerals: lining tabular }

rounded:
  card: 14px
  button: 9999px

spacing:
  section: "clamp(72px, 10vw, 128px) vertical"
  container: "min(1120px, 100% - 48px)"

components:
  header: sticky, translucent green-deep with blur, brass hairline bottom border, logo + serif brand name in brass small caps
  hero: warm paper background, two columns (copy left, real property photo right, 28px radius), italic brass-dark place line, large light serif headline, trust facts as a three-column stat row with hairline dividers, one load-in animation (respect reduced motion)
  button-primary-on-light: green fill, white text, pill, darkens to green-deep on hover
  button-primary-on-dark: brass fill, green-deep text, pill, 14px 26px padding, darkens to brass-light on hover, scales to .97 on press
  button-ghost: transparent, white text, 45% white border (on dark only)
  button-outline: transparent, green text and border, fills green on hover (on light)
  text-link: green, brass underline 2px offset .3em
  service-list: two-column rows divided by hairlines (not boxed cards)
  rental-card: photo on top, light serif price, white surface, 1px hairline border, 22px radius, shadow only on hover
  faq: details/summary rows, serif question, hairline dividers
  review: serif quote, CSS-drawn stars
  footer: green-deep, white serif headings, "Areas we serve" town links

rules:
  - One accent color (brass) plus the brand green for actions on light backgrounds. Never add a second bright color.
  - Headings are always the serif; everything you read at length is the sans.
  - No uppercase letter-spaced "eyebrow" labels above headings. Use the italic serif place line instead.
  - No colored stripe borders on one side of a box.
  - No emoji or unicode glyphs as icons (stars, arrows). Draw them in CSS/SVG.
  - Lists of services are hairline-divided rows, not grids of shadowed boxes.
  - Real photos of real Berkshires properties over stock imagery or illustrations.
  - Copy is plain and local: name towns, never "all of South County"; no prices on the FAQ.
  - Visible focus states and a themed text selection; respect prefers-reduced-motion.
---

# Pillar Property Management DESIGN.md

This file follows the DESIGN.md format from getdesign.md. Any AI coding tool that edits this site should read it first so new pages match the existing look. The values above are taken from `styles.css`; if the two disagree, `styles.css` wins and this file should be updated.

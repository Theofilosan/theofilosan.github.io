---
version: "1.0"
name: theofilosan.github.io arcade
description: "Design system for Theo's personal site: a retro arcade terminal. Dark cabinet background, scanlines, pixel headings, hard offset shadows, and mint/cyan/pink neon on near-black. Documented from the site stylesheet so new pages and project cards stay consistent."

colors:
  bg: "#080a12"
  surface: "#101521"
  line: "#30394c"
  text: "#edf4eb"
  muted: "#aab9be"
  green: "#8df3c0"
  cyan: "#79d6f0"
  pink: "#ed91d6"
  shadow-green: "#214b45"
  shadow-cyan: "#244652"
  track: "#263046"

typography:
  pixel-heading:
    fontFamily: Press Start 2P
    fontSize: clamp(1.05rem, 2.4vw, 1.6rem)
    fontWeight: 400
    lineHeight: 1.6
  hero-title:
    fontFamily: Press Start 2P
    fontSize: clamp(1.5rem, 3.6vw, 2.9rem)
    fontWeight: 400
    lineHeight: 1.5
  body:
    fontFamily: IBM Plex Mono
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
  micro-label:
    fontFamily: IBM Plex Mono
    fontSize: 11px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0.08em
  card-title:
    fontFamily: IBM Plex Mono
    fontSize: clamp(1.3rem, 2.2vw, 1.8rem)
    fontWeight: 400
    lineHeight: 1.3

rounded:
  none: 0px

spacing:
  card-pad: 25px
  card-gap: 16px
  section: 95px
  page-width: 1120px

components:
  cta-button:
    backgroundColor: "{colors.green}"
    textColor: "{colors.bg}"
    borderColor: "{colors.green}"
    rounded: "{rounded.none}"
    padding: 10px 17px
    minHeight: 48px
    shadow: "4px 4px 0 {colors.shadow-green}"
  cta-button-secondary:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.cyan}"
    borderColor: "{colors.cyan}"
    rounded: "{rounded.none}"
    shadow: "4px 4px 0 {colors.shadow-cyan}"
  card:
    backgroundColor: "{colors.surface}"
    borderColor: "{colors.line}"
    rounded: "{rounded.none}"
    padding: "{spacing.card-pad}"
    shadow: "inset 3px 0 0 #284c4d"
  level-hud:
    backgroundColor: "rgba(8,10,18,.96)"
    borderColor: "{colors.green}"
    textColor: "{colors.green}"
    typography: "{typography.micro-label}"
    shadow: "4px 4px 0 #22383a"
  nav:
    backgroundColor: "rgba(8,10,18,.94)"
    borderColor: "{colors.line}"
---

# Portfolio design

Keep the retro arcade look across the home page and any future project pages. `style.css` is the source of truth for the tokens above. Use the pixel font for the wordmark and display headings, and IBM Plex Mono for readable copy. Keep the existing mint, cyan and pink accents, the thin borders, and square, hard-shadowed buttons. The scanlines and Level / XP display belong to the site shell; don't make each project invent its own effect.

## Project cards and detail pages

- Reuse `.work-card` and its order: number, category, title, short summary, stack, then relevant links. Use the category line for type, not for claims about project status. If a project is in progress, say so plainly.
- A detail page keeps the same header, footer and `.page-width`. Start with a link back to Projects, then a section label, one project title, a short explanation of what it does, and one clear link to the repo or demo if available. Follow with the problem, what was built, and evidence (a screenshot, result, or demo). Keep implementation details below the summary.
- Keep mint for primary actions and focus, cyan for secondary actions and tech labels, and pink for small details. Leave source links and status legible without color or hover.

## Small screens and keyboard

- Follow the existing single-column project grid at 900px and page gutter change at 650px. Let links and labels wrap. Check that navigation and the Level / XP display do not cover content at narrow widths.
- Use the visible keyboard focus outline and the skip link. Keep normal text at 4.5:1 contrast or better. Don't hide information behind hover or an animated reveal, and keep reduced-motion styles in place.
- Reuse the existing styles before adding new fonts, effects, or dependencies. Project pages should feel like part of the same site.

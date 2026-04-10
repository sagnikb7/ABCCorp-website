# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A zero-dependency, editorial company website template. No build tools, no frameworks, no package manager — just static files. The only external dependency is Google Fonts (Inter + Instrument Serif).

## Development

Open `index.html` in a browser. No build step required. For live reload:
```bash
npx serve .
# or
python3 -m http.server
```

## Architecture

Two-layer CSS system where all styling flows from design tokens:

1. **`css/design-system.css`** — Design tokens only (CSS custom properties in `:root`). Colors, typography, spacing, shadows, transitions. Change the brand here and everything adapts.
2. **`css/style.css`** — All component styles. References tokens exclusively — no hardcoded values. Also contains the full light-mode override (`[data-theme="light"]`) and print stylesheet.

**`index.html`** — Single-page site with all sections, inline SVG icons, and ~200 lines of vanilla JS at the bottom.

**`case-study.html`** — Secondary page template for project write-ups / blog posts. Uses the same CSS files; page-specific styles are in an inline `<style>` block.

**`404.html`** — Custom not-found page with inline styles.

## Design Constraints

These are intentional design decisions, not bugs:

- **Square corners** — all `--radius-*` tokens are `0`. Do not add border-radius.
- **No gradients** — flat solid backgrounds only, alternating dark (#0A0A0A) / light (#FAFAFA).
- **Left-aligned** — no centered section headers. Editorial = asymmetric.
- **Monochrome + one accent** — only 3 primary color shades exist (400, 500, 700). The accent is Coral Flame (#E07050). Do not add additional color shades unless the CSS actually uses them.
- **Mixed font weights** — ultra-thin (100–200) for display/headlines, 700–900 for emphasis. The contrast *is* the design.
- **Icons only in contact/social** — services and section headers use typography and numbers, not icons.
- **Default theme is dark** — the light mode is opt-in via the toggle button. Do not auto-switch based on OS preference.

## Changing the Brand Color

Edit 3 tokens in `css/design-system.css`, then update these 3 places:
- `manifest.json` → `theme_color`
- `icon.svg` → `fill` attribute
- `index.html` → inline favicon SVG (url-encoded fill `%23HEXVAL`)

## Key Patterns

- **Dark/light mode** — `[data-theme]` attribute on `<html>`, toggled via JS, persisted in `localStorage`. Light mode overrides are in a dedicated section of `style.css`.
- **Loading intro** — `.loader` overlay fades out 600ms after `window.load`, then `body.loaded` triggers hero stagger animations.
- **Hero stagger** — `.hero-stagger` elements animate in sequentially via `transition-delay` (only after `body.loaded` class is added).
- **Custom cursor** — CSS `body::after` pseudo-element positioned via `--cx`/`--cy` custom properties set by JS `mousemove`. Disabled on touch devices via `(pointer: coarse)`.
- **Parallax dots** — `.hero-dots` div moves via JS `mousemove` on the hero section. Separate from `::before`/`::after` so it can be transformed independently.
- **Section textures** — `#about`, `#portfolio`, `#contact`, and `.section-cta` each have a `::before` dot grid with unique `mask-image` positions and spacing. These sections set `position: relative; overflow: hidden` and their `.container` gets `z-index: 1` so content stays above the texture.
- **Form submission** — `fetch` POST to Formspree (form-ID endpoint, `formspree.io/f/ID`) with JSON Accept header. On success, form hides and `#form-success` shows. On error, `#form-error` shows. Inline validation on blur + submit.
- **Sections alternate** `section-dark` and `section-light` classes. Where two dark sections are adjacent (Tech Stack → Portfolio), a `1px` border-top on `#portfolio` provides visual separation.
- **Numbered lists** (services, portfolio) use a CSS grid with a large thin number + content column.
- **Horizontal scroll** (tech stack) uses `overflow-x: auto` + `scroll-snap-type: x mandatory` + drag-to-scroll JS. Edge fade gradients on `.hscroll-wrapper::before`/`::after` indicate overflow direction; JS toggles `.scrolled-start`/`.scrolled-end` classes. A `.hscroll-hint` label hides on first scroll.
- **Scroll handling** — header background, back-to-top button, and scroll progress bar are all driven by a single `requestAnimationFrame`-throttled scroll listener to avoid layout thrashing.
- **Reduced motion** — `prefers-reduced-motion: reduce` disables all CSS animations/transitions instantly, hides the loader and typing cursor, and skips the JS typewriter and parallax effects.
- **JSON-LD** structured data (`ProfessionalService`) in `<head>` — update when deploying to a real domain.

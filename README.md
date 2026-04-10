# ABC Corp — Editorial Company Website

A typography-forward, zero-dependency website template. No build tools, no frameworks, no package manager — just open `index.html` in a browser.

## File Structure

```
├── index.html             # Single-page site with all sections + inline JS
├── case-study.html        # Case study / blog post template page
├── 404.html               # Custom 404 page
├── css/
│   ├── design-system.css  # Design tokens (colors, type, spacing, shadows)
│   └── style.css          # All component styles
├── icon.svg               # SVG app icon (PWA manifest + favicon)
├── manifest.json          # PWA manifest
├── robots.txt             # Search engine crawl rules
├── sitemap.xml            # Sitemap for SEO
├── CLAUDE.md              # AI assistant context
└── README.md
```

## Sections

Hero (typed word animation + stagger reveal) · Services (numbered list) · About (mission/vision) · Stats · Tech Stack (horizontal scroll) · Portfolio (full-width rows) · CTA · Careers · Contact (form with success/error states + interactive info) · Footer

## Design Direction

Editorial / typography-forward — inspired by Apple, Nothing, and award-winning agency sites.

- **Monochrome + one accent** — true gray surfaces, single coral-flame accent color
- **Mixed weights** — ultra-thin (100-200) for oversized display type, bold (700-900) for emphasis
- **Dual typefaces** — Inter for everything, Instrument Serif italic for the hero accent line
- **Square corners** — all border-radius set to 0
- **Flat backgrounds** — no gradients, alternating black/off-white sections
- **Left-aligned** — no centered section headers
- **Scroll progress** — 2px accent-colored bar at the top tracks page position
- **Section textures** — subtle dot grid patterns with `mask-image` fade; hero has mouse-move parallax + dual accent glows, about/portfolio/contact/CTA each have uniquely positioned grids with varied spacing
- **Custom cursor** — small dot that expands on hover over interactive elements (desktop only)
- **Loading intro** — brief brand wordmark pulse before content reveals
- **Dark/light mode** — toggle in header, persisted in localStorage (dark is default; does not auto-switch based on OS preference)

## Customization

### Colors

Edit three lines in `css/design-system.css`:

```css
--color-primary-400: #ED8A6E;  /* light — hover, subtle accents */
--color-primary-500: #E07050;  /* base — buttons, links, accent */
--color-primary-700: #B8503A;  /* dark — button hover states */
```

Then update the matching hex in `manifest.json` (`theme_color`), `icon.svg` (fill), and the inline favicon in `index.html`.

### Typography

The template loads [Inter](https://rsms.me/inter/) (weights 100-900) and [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) (italic) from Google Fonts.

1. Update the `<link>` in `index.html` `<head>`
2. Update `--font-sans`, `--font-display`, or `--font-serif` in `design-system.css`

Font sizes use `clamp()` for fluid scaling — no breakpoint-specific overrides needed.

### Content

All content lives in `index.html`. The HTML is semantic and flat. Find-and-replace the company name, update the text, done.

### Icons

Inline SVGs (Lucide-style, stroke-width 1.5) used only in contact details and social links. To swap one, grab an SVG from [Lucide](https://lucide.dev/) or [Heroicons](https://heroicons.com/) and paste it in.

### Adding Pages

Use `case-study.html` as a template for additional pages (blog posts, project details, etc). It shares the same CSS and design tokens — just update the content.

## Tech Stack

- **HTML5** — semantic, accessible markup with JSON-LD structured data
- **CSS3** — custom properties, Grid, Flexbox, `clamp()`, `scroll-snap`, CSS masks, `mix-blend-mode`, print stylesheet
- **Vanilla JS** — ~230 lines: mobile nav, rAF-throttled scroll handler (header, back-to-top, progress bar), IntersectionObserver animations, typewriter effect, drag-to-scroll with scroll indicators, parallax dots, custom cursor, loading intro, dark/light toggle, inline form validation, async form submission
- **Google Fonts** — Inter + Instrument Serif (only external dependency)

No jQuery, no Bootstrap, no Tailwind, no build step.

## Accessibility

- Skip-to-content link (visible on Tab)
- Visible `:focus-visible` outlines on all interactive elements
- `aria-label` on icon-only buttons and links
- Semantic HTML landmarks (`header`, `nav`, `main`, `footer`)
- `prefers-reduced-motion` support — all animations, transitions, typewriter, and parallax are disabled for users who request reduced motion

## Browser Support

All modern browsers (Chrome, Firefox, Safari, Edge — last 2 versions). Uses CSS `mask-image` for the hero dot pattern and `mix-blend-mode` for the custom cursor, both degrade gracefully. Custom cursor disabled on touch devices.

## Deployment

Static files — drop them anywhere:

```bash
# Netlify
netlify deploy --prod --dir .

# Vercel
vercel --prod

# GitHub Pages — push to gh-pages branch

# Any web server — copy files to your www root
```

Configure your server to use `404.html` for not-found responses.

## Contact Form

The contact form submits to [Formspree](https://formspree.io/) via `fetch` with JSON response handling. Uses the modern form-ID endpoint format (`formspree.io/f/YOUR_FORM_ID`). On success, the form hides and a confirmation message appears. On error, an error message appears below the form.

Replace `YOUR_FORM_ID` in the `<form>` action URL with your actual Formspree form ID from your dashboard.

Inline validation runs on blur and submit — no browser default popups. Error messages appear below invalid fields in the accent color.

## SEO & Social

- Open Graph and Twitter Card meta tags in `<head>`
- JSON-LD structured data (`ProfessionalService` schema)
- Critical font weights (200, 700) preloaded for faster first paint
- `robots.txt` and `sitemap.xml` included

Update `og:url`, `og:image`, and the JSON-LD values when deploying to your domain.

## License

Use it however you want.

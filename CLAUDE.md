# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Coaching website for Dan Bough at CompletelyHumanCoaching.com. Static site processed by Jekyll (GitHub Pages). No npm, no webpack — Jekyll is the only build step.

## Development

Pages use Jekyll layouts, so opening HTML files directly with `file://` won't work. For local preview run `jekyll serve` (requires the `github-pages` gem or `jekyll` installed). Push to GitHub Pages to see the live result.

## Architecture

Pages are HTML files with YAML front matter. Shared structure lives in `_layouts/default.html`.

**Shared assets:**
- `shared.css` — design tokens, reset, typography, header, footer, scroll reveal
- `shared.js` — nav toggle + IntersectionObserver scroll reveal
- `_layouts/default.html` — `<head>`, header HTML, footer HTML, grain SVG, shared asset links

**Per-page assets** (CSS only, page-specific styles):
- `index.css`, `intake.css`, `schedule/style.css`, `resources/style.css`

**Front matter keys** used by the layout:
- `title`, `description` — `<title>` and meta description
- `stylesheet` — path to page-specific CSS (e.g. `/index.css`)
- `robots` — robots meta value (e.g. `"noindex"`, `"noindex, nofollow"`)
- `minimal_header: true` — hides nav (logo only); used on intake page
- `landing: true` — single-page mode: hides nav, makes the logo a non-link, and trims the footer to the copyright line so nothing leads off the page; used on `/tech-managers/`
- `og_title`, `og_description`, `og_url`, `og_image` — OG/Twitter tags

**Contact form:** Formspree (`https://formspree.io/f/mlgwlgez`), async fetch submission with inline success/error state.

**Hosting:** GitHub Pages. `CNAME` contains the custom domain.

## Design system

The look matches becompletelyhuman.com (branch `design/becompletelyhuman-look`): dark warm near-black background, white headings, warm-gray body text, and ONE accent, Ember `#ff7a3d`. No second accent color, no gradients other than the soft Ember glow behind heroes.

Brand tokens live on `:root` in `shared.css`:

| Token | Use |
|---|---|
| `--bg` / `--surface` / `--surface-2` | Page background / alternating sections and cards / hover |
| `--border` | Borders, dividers |
| `--heading` | Headings (white) |
| `--text` / `--text-dim` | Body text / secondary and small print |
| `--accent` / `--accent-hi` / `--on-accent` | Ember: links, buttons, labels / hover / text on Ember |

The old token names (`--cream`, `--warm-off`, `--sand`, `--clay`, `--bark`, `--ember`, `--soil`, `--ink`, `--muted`) still exist and map onto the new ones, so page stylesheets keep working. Use the new names in new code.

Font: **Inter** (headings 800 weight with tight letter-spacing). Header wordmark: "Completely" white, "Human" Ember, "Coaching" in body gray. Logo mark: `logo-mark.svg` (header) and `logo-large.svg`, copied from becompletelyhuman.com; favicon is `favicon.ico`. Never redraw or recolor the mark. Buttons: Ember with white text, 10px radius. Max content width: `680px` (`--max-w`).

## Voice and tone

Copy is warm, direct, and unpolished — "a human, not a brand." Avoid corporate, self-help, or motivational language. Dan's established voice: honest, unhurried, grounded. When editing or writing copy, match this register.

The coaching practice is open to everyone — not men-specific. Keep all copy gender-neutral.

# CLAUDE.md — MacDonald Law Office Website

## Project Overview

This is a **static single-page HTML website** for MacDonald Law Office, a legal services firm in Smiths Falls, Ontario. There is no build process, no package manager, and no JavaScript framework. The entire site lives in one HTML file.

## File Structure

```
web2026/
├── index.html     # The entire website (HTML + inline Tailwind config)
├── screen.png     # Screenshot/design reference image
└── README.md      # Minimal project description
```

## Tech Stack

| Technology | How it's used |
|---|---|
| **Tailwind CSS v3** | CDN (`cdn.tailwindcss.com`), with `@tailwindcss/forms` and `@tailwindcss/container-queries` plugins |
| **Material Symbols Outlined** | Google-hosted icon font via `<link>` |
| **Public Sans** | Google Fonts import |
| **Google Maps** | Embedded `<iframe>` in the contact section |

No npm, no Node.js, no bundler, no TypeScript, no tests, no backend.

## Development Workflow

**To view the site locally:**
```bash
# Any static file server works, e.g.:
python3 -m http.server 8080
# then open http://localhost:8080
```

**To edit:** Open `index.html` directly in your editor. All HTML, styles, and configuration are in this one file.

**To deploy:** Upload `index.html` (and `screen.png` if needed) to any static host (GitHub Pages, Netlify, S3, etc.).

## Tailwind Configuration

The Tailwind theme is configured inline inside a `<script>` tag at the top of `index.html`:

```js
tailwind.config = {
  darkMode: "class",
  theme: {
    extend: {
      colors: {
        primary: "#1773cf",
        "primary-dark": "#0d4f91",
        gold: "#C5A059",
        "background-light": "#f6f7f8",
        "background-dark": "#111921",
      },
      fontFamily: { sans: ["Public Sans", "sans-serif"] },
      borderRadius: { "4xl": "2rem", "5xl": "2.5rem" },
    },
  },
};
```

Always use these named color tokens (`primary`, `gold`, etc.) rather than arbitrary hex values when possible.

## Page Structure (Sections)

| Section ID | Content |
|---|---|
| *(header)* | Logo, nav links (About, Practice Areas, Contact) |
| *(hero)* | Background image, headline, two CTA buttons |
| `#practice-areas` | 3-column card grid (Real Estate, Criminal Defence, Wills & Estates) |
| `#about` | Lawyer bio (Mark P. MacDonald), photo, stats |
| `#contact` | Contact form, Google Map embed, phone/email/address |
| *(footer)* | Nav links, office hours, legal disclaimer |

Navigation uses anchor links (`href="#practice-areas"`, `href="#contact"`, etc.).

## Coding Conventions

### HTML
- Use semantic elements: `<header>`, `<main>`, `<section>`, `<footer>`, `<nav>`
- Sections are identified by `id` attributes for anchor navigation
- Icons use `<span class="material-symbols-outlined">icon_name</span>`

### Styling (Tailwind)
- **Utility-first**: all styles via Tailwind classes, no external CSS files
- **Mobile-first responsive**: `sm:`, `md:`, `lg:` breakpoints
- **Dark mode**: use `dark:` variants alongside light defaults

**Standard layout container:**
```html
<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
```

**Standard section padding:**
```html
<section class="py-20">
```

**Standard card hover pattern:**
```html
class="... hover:border-gold/30 hover:bg-white hover:shadow-xl transition-all duration-300"
```

**Standard form input:**
```html
class="h-12 w-full rounded-lg border px-4 text-base focus:border-primary focus:outline-none focus:ring-1 focus:ring-primary"
```

**Standard link hover:**
```html
class="... hover:text-primary transition-colors"
```

### Typography hierarchy
- Hero heading: `text-4xl sm:text-5xl md:text-6xl font-bold`
- Section headings: `text-3xl sm:text-4xl font-bold`
- Body text color: `text-[#637588]` (gray) or `text-[#111418]` (dark)

## What Does NOT Exist

- No `package.json` / npm — do not try to run `npm install` or `npm run`
- No JavaScript framework (React, Vue, etc.)
- No TypeScript
- No automated tests
- No backend / API routes
- No environment variables or `.env` files
- No CI/CD pipelines
- No linting or formatting config

## Git Workflow

- **Default branch:** `master`
- **Active development branch:** `claude/add-claude-documentation-lWTzY`
- **Remote:** `origin` (local proxy at `http://local_proxy@127.0.0.1:43521/git/macdonlw/web2026`)

Push with:
```bash
git push -u origin claude/add-claude-documentation-lWTzY
```

## Contact Form Note

The contact form in `#contact` currently has `type="button"` on its submit button and no `action` attribute — **it is not functional**. If wiring up form submission, add a backend endpoint or a service like Formspree/Netlify Forms.

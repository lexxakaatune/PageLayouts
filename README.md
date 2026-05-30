# Page Layouts

A collection of responsive, mobile-first page layouts built with CSS Grid and Flexbox. No frameworks. No build steps. Just copy the folder, swap the content, and ship.

I built these because I was tired of starting every project from a blank HTML file. These are the layouts I reach for most often — a dashboard, a blog, a portfolio, documentation, and a landing page. Each one is semantic, accessible, and works on a phone without any media query hacks.

chrckouts here: https://lexxakaatune.github.io/PageLayouts/

---

## What's inside

| Layout | Folder | Best for |
|--------|--------|----------|
| **Dashboard** | `dashboard/` | Admin panels, analytics, SaaS backends. Off-canvas sidebar on mobile, fixed sidebar on desktop. |
| **Blog** | `blog/` | Content sites with featured posts, article grids, and sidebars. Single column on mobile, content + sidebar on desktop. |
| **Portfolio** | `portfolio/` | Personal sites, agency pages, freelancer showcases. Hero + projects + about + contact. |
| **Documentation** | `documentation/` | API docs, guides, README sites. Collapsible sidebar nav + content area with code blocks. |
| **Landing Page** | `landing-page/` | Product launches, SaaS homepages, marketing sites. Hero + features + pricing + CTA. |

---

## How to use

1. Download or clone the repo.
2. Open `index.html` in the root to browse all layouts.
3. Click any layout to preview it.
4. Copy the folder into your project and replace the placeholder content.
5. Tweak the CSS variables in `style.css` to match your brand.

That's it. No npm install. No webpack. No tailwind config.

### Customizing colors

Every layout uses CSS custom properties. Change a few variables and the whole page updates:

```css
/* dashboard/style.css */
:root {
  --dash-sidebar-bg: #0a0a0a;     /* dark sidebar */
  --dash-accent: #f59e0b;          /* amber accent */
  --dash-sidebar-width: 280px;     /* wider sidebar */
}
```

```css
/* landing-page/style.css */
:root {
  --land-accent: #7c3aed;          /* purple CTA buttons */
  --land-hero-bg: #faf5ff;         /* light purple hero */
}
```

---

## Layout notes

### Dashboard

The sidebar is hidden off-canvas on mobile and slides in when you tap the hamburger button. On desktop (1024px+), the sidebar is always visible and the main content shifts over. The stat cards stack in a single column on mobile, go to 2 columns on tablet, and 4 columns on desktop.

### Blog

The featured post stacks image on top of text on mobile. On desktop, it becomes a side-by-side grid. The post grid is 1 column on mobile, 2 columns on tablet and up. The sidebar only appears on desktop — on mobile, those widgets simply don't render (no hidden overflow or awkward stacking).

### Portfolio

Hero section uses `clamp()` for fluid typography. Project cards lift on hover with a shadow. The grid is 1 column on mobile, 2 on tablet, 3 on desktop. Buttons stack vertically on mobile and go horizontal on tablet.

### Documentation

The sidebar nav collapses behind a hamburger on mobile. On desktop, it's a fixed left sidebar. Code blocks have horizontal scroll on mobile so they don't break the layout. The prev/next footer links help users navigate between pages.

### Landing Page

Hero section stacks text above image on mobile, side-by-side on desktop. Features and pricing cards go from 1 column to 3 columns. The highlighted pricing card gets a colored border and shadow to draw attention.

---

## Root index.html

The `index.html` in the project root is a simple directory page that links to all layouts. Open it to browse and preview everything in one place. It's pure HTML/CSS — no JavaScript.

---

## Browser support

Tested in the latest versions of Chrome, Firefox, Safari, and Edge. Uses standard CSS like Grid, Flexbox, `clamp()`, and custom properties. Mobile-first approach means it works on old phones even if some desktop flourishes don't.

---

## Contributing

Found a bug? Want to add a layout? Open an issue or pull request. A few ground rules:

- Keep it framework-free. Plain HTML/CSS only.
- Mobile-first CSS. Start with the small screen, add complexity at larger breakpoints.
- Use semantic HTML. `<header>`, `<main>`, `<aside>`, `<article>`, `<nav>`, etc.
- CSS variables for theming. Colors, spacing, and fonts should be adjustable from `:root`.

---

## License

MIT. Do whatever you want with it. Use it in commercial projects, personal projects, client work, whatever. No attribution required (though it's nice if you do). Just don't blame me if something breaks.

---

## Why I made this

I got tired of rebuilding the same page structures over and over. A dashboard is always sidebar + header + grid. A blog is always header + featured post + grid + sidebar. A landing page is always hero + features + pricing + CTA. I extracted the patterns I use most, made them responsive from the ground up, and documented them so I can grab one and start writing content instead of wrestling with layout code.

Hope they save you some time too.

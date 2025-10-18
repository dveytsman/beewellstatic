# Bee Well Veterinary Care PLLC — Static Site

Mobile-first, single-page site built with Tailwind (CDN).

## Quickstart (local)
Open `index.html` in your browser.

## Deploy to GitHub Pages (project site)
1) Create a repo (e.g., `beewell-static`), then:
```bash
git init
git add .
git commit -m "Initial commit: Bee Well static site"
git branch -M main
git remote add origin git@github.com:<your-username>/beewell-static.git
git push -u origin main
```
2) In GitHub **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** / root (`/`)
3) Your site will publish at `https://<your-username>.github.io/beewell-static/`

> If you want it at a custom domain later, add `CNAME` with your domain and point DNS to GitHub Pages.

## Editing
- Update phone/email/address in the top bar and contact section.
- Swap the hero image `<img>` for a clinic photo.
- Colors are set in the Tailwind config in `<head>`.

## Basic SEO (add later when ready)
Paste inside `<head>`:
```html
<meta property="og:title" content="Bee Well Veterinary Care PLLC" />
<meta property="og:description" content="Veterinary clinic in Long Island, NY. Compassionate care for cats and dogs. Mon–Fri 9–5." />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://<your-domain>/" />
<meta property="og:image" content="https://<your-domain>/og-image.jpg" />
<meta name="twitter:card" content="summary_large_image" />
<link rel="canonical" href="https://<your-domain>/" />
```

Create `robots.txt`:
```
User-agent: *
Allow: /
Sitemap: https://<your-domain>/sitemap.xml
```

## Accessibility & performance quick checks
- Tap targets ≥ 44px; we include a sticky **Call** button on mobile.
- Sufficient contrast (teal on white, white on teal).
- Alt text on images; focus styles visible (skip link included).
- Performance: compress hero image, lazy-load if large, host assets on Pages.

## Roadmap
- Add appointment form (or Google Calendar/Calendly link).
- Add FAQs & testimonials.
- Schema.org Organization & LocalBusiness metadata.

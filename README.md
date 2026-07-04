# PureSpace Facility Services — Website

A premium, responsive, SEO-optimized marketing website for a professional
housekeeping & facility management company based in **Mumbai, India**.

Built with **HTML5, CSS3, JavaScript (ES6) and Bootstrap 5** — no build step required.
Just open `index.html` in a browser or deploy the folder to any static host.

## Pages
| File | Purpose |
|------|---------|
| `index.html` | Home — hero, about, services, why-choose, industries, process, testimonials, FAQ, contact |
| `about.html` | Company story, mission, vision, values, management, why clients trust us |
| `services.html` | Detailed sections for all 10 services (features, benefits, industries, FAQ, CTA) |
| `industries.html` | Sector-specific sections (societies, offices, hospitals, schools, warehouses, retail, banks, complexes) |
| `gallery.html` | Before & after, staff at work, equipment |
| `contact.html` | Large enquiry form, request-callback form, map, hours, WhatsApp, click-to-call |
| `404.html` | Friendly not-found page |

## Assets
- `css/style.css` — design system (brand tokens, components, animations, responsive)
- `js/main.js` — sticky nav, mobile menu, scroll reveal, animated counters, back-to-top, form handling, lazy-image fade
- `sitemap.xml`, `robots.txt`, `site.webmanifest`

## Lead-generation features
Floating WhatsApp button · sticky "Get Quote" button · click-to-call · contact form on every page ·
request-callback form · newsletter subscription · CTA band after major sections.

## Before going live — replace these placeholders
1. **Domain** — swap `https://www.purespacefacility.in/` in all canonical/OG tags, `sitemap.xml`, `robots.txt`.
2. **Brand name / logo** — currently "PureSpace Facility Services" with a Bootstrap-icon logo mark.
3. **Phone** — `+91 98200 00000` (in `tel:`, `wa.me/919820000000` and visible text).
4. **Email** — `info@purespacefacility.in`.
5. **Address & map** — Andheri East placeholder; update the Google Maps `q=` embed and schema geo.
6. **Images** — currently Unsplash URLs (need internet). Replace with your own photos in `/assets/` for best performance & branding. Each has `loading="lazy"` and width/height set.
7. **OG image** — add `assets/og-cover.jpg` (1200×630) and app icons for the manifest.
8. **Forms** — currently front-end demo only (no backend). Wire the `<form data-demo>` elements to your mailer/CRM/Formspree endpoint.

## SEO implemented
- Unique SEO-friendly meta **titles** & **descriptions** per page, targeting keywords such as
  *Housekeeping Services Mumbai, Office Housekeeping Mumbai, Commercial Cleaning Services Mumbai,
  Facility Management Mumbai*.
- **Open Graph** + **Twitter Card** tags.
- **Schema.org** `CleaningService`/`LocalBusiness` (home) + `BreadcrumbList` (interior pages).
- **Canonical URLs**, visible **breadcrumbs**, proper **H1 → H2 → H3** hierarchy.
- **XML sitemap** + **robots.txt** with sitemap reference.
- Performance: preconnect to font/CDN hosts, lazy-loaded images, minimal JS, deferred non-critical work.

### robots.txt recommendations
The included `robots.txt` allows all crawlers and references the sitemap. Once live, also:
- Submit `sitemap.xml` in **Google Search Console** and **Bing Webmaster Tools**.
- Add the site to a **Google Business Profile** for local pack visibility in Mumbai.
- Keep the canonical domain consistent (pick either `www` or non-`www` and 301-redirect the other).

## Accessibility & compatibility
Semantic landmarks, `aria-label`s on icon buttons/links, labelled form fields, keyboard-navigable
accordion (Bootstrap), `prefers-reduced-motion` support, and responsive mobile-first layout tested
down to small phones. Works across modern Chrome, Edge, Firefox and Safari.

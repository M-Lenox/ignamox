# Ignamox Website

Static website for Ignamox - custom software development and IT solutions based in Nairobi, Kenya.

## Tech Stack

- HTML5, CSS3, JavaScript
- Bootstrap 5
- AOS, Swiper, GLightbox, Isotope

## Development

```bash
cd /home/bake/ignamox
python3 -m http.server 8000
```

## Deployment

Static files - deploy to any static hosting (Netlify, Cloudflare Pages, Vercel, GitHub Pages).

## Notes

- The contact form uses Netlify Forms (`name="contact"`, `data-netlify="true"`). It submits via
  fetch with a graceful fallback UI. Deploy to Netlify so form submissions are captured; on other
  hosts, wire the form to a form backend (e.g. Formspree) and update `assets/js/main.js`.
- Before going live:
  - Replace `https://www.example.com` in `index.html`, `service-details.html`, `robots.txt`, and `sitemap.xml`.
  - Remove or update `<meta name="robots" content="noindex, nofollow">` in both pages.
  - Fill in real social profile URLs (footer/contact link `href="#"` placeholders).
- The files in `assets/img/*` are currently JPEG data with a `.webp` extension. They render fine in
  modern browsers but should ideally be converted to true WebP (or renamed to `.jpg`) before production.
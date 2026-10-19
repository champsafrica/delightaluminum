# Delight Aluminum Glass & Steel — website

Static website for **Delight Aluminum Glass and Steel**, Blue Downs, Cape Town.
Developed and managed by [Digitalx](https://digitalxagency.io).

## Structure
- `*.html` — main pages (home, products, 6 product pages, gallery, about, contact, FAQ, areas, 404)
- `areas/*.html` — 25 local service-area landing pages
- `assets/css/style.css`, `assets/js/main.js` — shared styles and scripts
- `assets/img/` — transparent logo (`logo.png`), light logo for dark backgrounds (`logo-light.png`), icon mark (`mark.png`)
- `images/` — project photography
- `.htaccess` — HTTPS, non-www, clean URLs (`/about` instead of `/about.html`, old `.html` links 301-redirect), caching, security headers
- `sitemap.xml`, `robots.txt`

## Deploy
Upload the repository contents to the web root (`public_html`) on Apache/cPanel.
Pages use root-relative clean links, so preview through a web server, not by opening files directly.

Quote forms open WhatsApp (073 122 1382) with the visitor's details pre-filled. The Getclient badge (`gc-693296`) sits in every page footer.

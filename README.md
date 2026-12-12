# Fit With Ange

Marketing and enquiry website for Fit With Ange, a personal training business, built with plain HTML, CSS and JavaScript.

Live site: https://fitwithange.vercel.app

## What it does

- Presents the business across static pages: home, about, services, gallery and contact.
- Includes an enquiry page for prospective clients.
- Includes a login-protected admin dashboard, backed by Supabase, for viewing enquiries.
- Ships SEO and install files: sitemap, robots.txt and a web manifest.
- Includes a separate Python toolkit for exporting the account owner's own Instagram content for use on the site.

## Tech stack

- HTML, CSS and vanilla JavaScript, with no framework and no build step
- Supabase for data and authentication (schema and migrations in the supabase folder)
- Python scripts for the Instagram export toolkit
- Deployed on Vercel

## Project structure

```
site/                 Everything the browser loads (served as the site root)
  *.html              Pages (index, about, services, gallery, contact, enquire, admin)
  css/                Stylesheet
  js/                 Page scripts (main, admin, Supabase client, sanitising, motion effects)
  assets/             Images
  robots.txt, sitemap.xml, manifest.json
docs/SETUP.md         Setup guide for the Supabase backend
supabase/             schema.sql and migrations
_tools/instagram-sync/ Python Instagram export pipeline (scrape, analyze, inject; has its own README)
_templates/           instagram-feed.html preview widget
_shared/              page-partials.md, shared page markup
_archive/             Dead material, never loaded
```

## Running locally

The site is static, so there is nothing to install. Open `site/index.html` in a browser, or serve the folder with any static file server.

The enquiry and admin features need a Supabase project. Setup steps are in `docs/SETUP.md`.

Built by Basem Morkos for Angelina Farag / Fit With Ange as a client project.

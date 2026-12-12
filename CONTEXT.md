# site: the public Fit With Ange website

One job: the public marketing and enquiry site, served from `site/` as the Vercel web root.

## Inputs
- Working (this run): `site/` as a whole: the seven pages (`site/index.html`, `site/about.html`, `site/services.html`, `site/gallery.html`, `site/contact.html`, `site/enquire.html`, `site/admin.html`), `site/css/styles.css`, the scripts in `site/js/`, and images in `site/assets/img/`
- Reference (every run): `_shared/page-partials.md` (canonical head and markup partials for new pages)

## Process
1. Edit a page, style or script under `site/`. Keep relative links and asset paths relative (`css/...`, `js/...`, `assets/...`).
2. Serve it locally: `python -m http.server 8000 -d site`, then open `http://localhost:8000`.
3. Open each of the seven pages and follow the nav.

## Outputs
The static site. Vercel builds nothing: `vercel.json` sets `outputDirectory` to `site`.

## Check
A person opens all seven pages, follows the nav, and confirms the enquiry form still loads. Confirm `admin.html` is still excluded in `site/robots.txt` and marked `noindex`.

# FitWithAnge

Marketing and enquiry site for Fit With Ange, a personal training business. Plain HTML, CSS and vanilla JS, no build step, deployed to Vercel with `site/` as the web root. Enquiries and admin login use Supabase. The output is the live site.

## Where things live

| Folder | What it holds |
|---|---|
| `site/` | everything the browser loads: pages, `css/`, `js/`, `assets/img/`, `robots.txt`, `sitemap.xml`, `manifest.json` |
| `_tools/instagram-sync/` | the Instagram pipeline: `scrape.py`, `analyze.py`, `inject.py` (see its CONTEXT.md) |
| `_templates/` | `instagram-feed.html`, a preview widget. Copy it, don't edit in place |
| `_shared/` | `page-partials.md`, the canonical head and markup partials. Reference, read when adding a page |
| `docs/` | `SETUP.md`, the client-facing Supabase setup guide |
| `supabase/` | `schema.sql` and migrations. Database, not site |
| `_archive/` | dead material, never loaded (see `_archive/README.md`) |
| `.github/`, `vercel.json`, `.gitignore`, `README.md` | toolchain and repo files, stay at root |

## Route by task

| Task | Go to |
|---|---|
| change a page, style or script | [CONTEXT.md](CONTEXT.md): the site contract |
| add or refresh Instagram images or feed | [_tools/instagram-sync/CONTEXT.md](_tools/instagram-sync/CONTEXT.md) |
| add a new page | `_shared/page-partials.md`, then [CONTEXT.md](CONTEXT.md) |
| Supabase setup or backend | `docs/SETUP.md`, `supabase/schema.sql` |

## Rules

- `site/` is the public root. Keep relative links between pages and assets: the folder moves as a unit.
- Root-absolute URL paths (`/about`, `/enquire`) work because `site/` is served as `/`. `vercel.json` sets `cleanUrls` and `outputDirectory: "site"`.
- Never open or commit `.env*` files or `.mcp.json`.
- Instagram output is written into `site/` only after a person reviews `REPLACEMENTS.md`.

# ECTI Association — Website Archive

Static snapshot of the old WordPress site **https://ecti-thailand.org**, preserved
for reference before the original site is shut down.

## Structure

| Folder | Contents |
|--------|----------|
| `site/` | The archived website — HTML pages, CSS, JS, images (228 pages). Internal links are relative; browse from `site/index.html`. |
| `documents/` | All downloadable PDFs (magazines, proceedings, forms, announcements), keeping their original `wp-content/uploads/...` paths. Browse via `documents/index.html`. |
| `index.html` | Landing page → redirects to `site/`. |

## Notes / limitations

- This is a **static** archive. Dynamic features of the original site do **not** work:
  search, contact forms, comments, login.
- PDF links inside the pages were rewritten to point into `documents/`.
- **7 PDFs could not be archived** — they were already deleted (HTTP 404) from the
  original server (some 2018–2019 magazines and old election announcements). Their
  links remain but will 404.
- Captured with `wget` (see the crawl notes). Some redundant WordPress files
  (`feed/`, `wp-json/`, `?p=` shortlink duplicates) are included but harmless.

## Published site

GitHub Pages: enable in **Settings → Pages** (branch `main`, folder `/root`).
The published URL will be `https://<user>.github.io/ecti-archive/`.

# Architecture

## Folder structure

```text
dawidolko.pl/
├── index.html, projects.html, studies.html, blog.html,
│   gallery.html, hobbies.html, faq.html, contact.html, 404.html
├── projects/<slug>/index.html   # generated from data/projects.json
├── data/
│   ├── projects.json            # source of all project content
│   └── media.json               # generated list of screenshots per project
├── src/
│   ├── sass/                    # SASS partials (index/, blog/)
│   ├── css/                     # stylesheets the pages load
│   ├── js/                      # page scripts the pages load
│   └── assets/                  # images (work/<slug>/, og/, video/), fonts, downloads
├── scripts/
│   ├── generate-projects.js     # project pages, cards, sitemap, llms.txt, media.json, OG images
│   ├── prerender-blog.js        # writes blog posts into blog.html
│   ├── convert-heic.js
│   └── convert-to-webp.js
├── tests/seo.test.js            # JSON-LD and title/description checks
├── a11y/, support/              # accessibility panel, support button
├── pwa.js, sw.js, site.webmanifest
├── mail.php                     # contact form handler (hosted separately)
├── webpack.config.js
└── CNAME, robots.txt, sitemap.xml, llms.txt
```

## Main parts

- **Pages**: hand-written HTML with landmarks, a skip link and page-specific canonical, description and Open Graph tags. They load `src/css/*.css` and `src/js/*.js` without a bundle.
- **webpack**: `webpack.config.js` takes every file in `src/js` plus `pwa.js` and `sw.js` as entries and writes `dist/` (git-ignored). Its own comment says this is a check that all scripts parse and bundle, not what the site ships.
- **Project generator**: `scripts/generate-projects.js` reads `data/projects.json`, discovers media in `src/assets/img/work/<slug>/` and writes the detail pages (with a CSP meta tag), listing cards, `sitemap.xml`, `llms.txt`, `data/media.json` and, with `sharp`, social images.
- **Blog prerender**: `scripts/prerender-blog.js` runs `src/js/blog.js` against a stub document and writes the resulting markup into `blog.html`; `blog.js` skips rendering when the posts are already there.
- **Contact form**: the form in the pages posts to `https://form.dawidolko.pl/mail.php`, because GitHub Pages does not run PHP.
- **Tests**: `tests/seo.test.js` checks that JSON-LD cannot break out of its `<script>` tag, that every JSON-LD block on every page parses, and that project titles and descriptions stay within length limits.

## Data flow

```mermaid
flowchart LR
  A[data/projects.json] -->|npm run generate:projects| B[projects/*/index.html, cards, sitemap.xml, llms.txt]
  A --> C[data/media.json]
  M[src/assets/img/work/slug/] --> B
  B -->|git push| D[GitHub Pages: dawidolko.pl]
  A -->|npm run projects:sync in portfolio| E[olkodawid.dawidolko.pl]
  C --> E
```

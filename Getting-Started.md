# Getting Started

## Prerequisites

- Node.js and npm. The README asks for Node 16 or newer; `npm test` uses `node:test`, which needs Node 18 or newer.

## Clone and install

```bash
git clone https://github.com/dawidolko/dawidolko.pl.git
cd dawidolko.pl
npm install
```

## Viewing the site

The pages are plain HTML that load `src/css/*.css` and `src/js/*.js` directly, so any static file server started in the repository root shows the site as it is deployed. See the [[FAQ]] for why `npm start` is not the way to browse it.

## Scripts

From [`package.json`](https://github.com/dawidolko/dawidolko.pl/blob/main/package.json):

```bash
npm start                    # webpack serve --open --mode development
npm run build                # webpack --mode production (a parse/bundle check, output in dist/)
npm run build:js             # same as build
npm test                     # node --test tests/seo.test.js
npm run generate:projects    # node scripts/generate-projects.js
npm run prerender:blog       # node scripts/prerender-blog.js
npm run build:css            # sass compile (see FAQ before running)
npm run watch:css            # sass --watch
```

## Regenerate project pages

After editing `data/projects.json` or adding media to `src/assets/img/work/<slug>/`:

```bash
npm run generate:projects
npm test
```

The script writes `projects/<slug>/index.html`, the cards on the home and projects pages, `sitemap.xml`, `llms.txt` and `data/media.json`. `sharp` is only needed for social images and video posters; the script header suggests `npm install --no-save sharp`, although `sharp` is already a dev dependency.

## Regenerate the blog markup

After editing a post in `src/js/blog.js`:

```bash
npm run prerender:blog
```

![Blog page with article cards and imagery](https://raw.githubusercontent.com/dawidolko/dawidolko.pl/main/docs/screenshots/blog.webp)

## Images (optional)

```bash
node scripts/convert-heic.js     # convert HEIC source photos
node scripts/convert-to-webp.js  # responsive WebP variants
```

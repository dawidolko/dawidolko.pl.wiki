# dawidolko.pl

![dawidolko.pl: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/dawidolko.pl/images/banner.jpg)

The personal website of Dawid Olko (the 2023-2024 version, still the main hub for his project list). It is a static multi-page site written without a frontend framework: hand-written HTML pages, styles authored in SASS, and plain JavaScript files loaded directly by the pages.

The site holds the full project list. `data/projects.json` is the single source for the generated project pages, the project cards, `sitemap.xml`, `llms.txt` and `data/media.json`, which the newer [portfolio](https://github.com/dawidolko/portfolio) site also reads.

Live site: [dawidolko.pl](https://dawidolko.pl/)

## Features

- Pages: Home, Projects, Studies, Blog, Gallery, Hobbies, FAQ, Contact and a 404 page
- A generated detail page per project under `projects/<slug>/` (64 in the repository today)
- Extensionless URLs (`/studies`, `/projects`) served from the matching `.html` file
- Blog posts prerendered into `blog.html` so crawlers see the text
- Contact form that posts to a separate PHP endpoint (`mail.php`)
- Image scripts that convert HEIC photos and produce responsive WebP variants
- SEO checks run with Node's built-in test runner
- Installable as a PWA, an accessibility panel on every page

![Home page of dawidolko.pl with hero section and navigation](https://raw.githubusercontent.com/dawidolko/dawidolko.pl/main/docs/screenshots/home.webp)

![Projects page listing portfolio work with descriptions and links](https://raw.githubusercontent.com/dawidolko/dawidolko.pl/main/docs/screenshots/projects.webp)

![Photo gallery page with a responsive image grid](https://raw.githubusercontent.com/dawidolko/dawidolko.pl/main/docs/screenshots/gallery.webp)

## Tech stack

From [`package.json`](https://github.com/dawidolko/dawidolko.pl/blob/main/package.json):

- HTML5, SASS (`sass`), vanilla JavaScript
- webpack 5 with `webpack-dev-server` (used as a build check, see [[Architecture]])
- `sharp` and `heic-convert` for images
- `kss` and `jsdoc` listed as dev dependencies for style and script docs
- PHP for the contact form handler
- GitHub Pages for hosting

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

Licence: [MIT](https://github.com/dawidolko/dawidolko.pl/blob/main/LICENSE).

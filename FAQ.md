# FAQ

**`npm start` opens a page with no site in it.**
The dev server serves `dist/`, which only holds the bundled scripts from the webpack check. The pages themselves are HTML files in the repository root; serve the root with any static file server to browse them.

**What does `npm run build` produce?**
`dist/` with one bundle per script. The site does not use it (it is git-ignored); the build only proves that every script parses and bundles.

**`npm run build:css` fails or breaks the styles.**
The script compiles `src/styles/main.scss`, a path that does not exist (the partials are in `src/sass/`), and writes to `docs/assets/css/main.css`, while the pages load `src/css/main.css`. [AGENTS.md](https://github.com/dawidolko/dawidolko.pl/blob/main/AGENTS.md) also warns that the compiled CSS was hand-edited after the last SASS build, so recompiling would drop rules such as the accessibility block. Reconcile the two before compiling.

**The README says the site is served from `docs/`. Is that right?**
No. `docs/` only holds README images and screenshots. The site is served from the repository root.

**I added screenshots for a project but they do not show.**
Media is discovered when the generator runs. Rerun `npm run generate:projects` after adding files to `src/assets/img/work/<slug>/`.

**`npm test` fails on a project title or description.**
The test enforces length limits on the generated title and meta description per project. Shorten the fields in `data/projects.json` and regenerate.

**I edited a blog post and the page did not change.**
`blog.html` holds prerendered markup and `blog.js` skips rendering when it finds it. Run `npm run prerender:blog` after editing `src/js/blog.js`.

**Does the contact form work locally?**
It posts to `https://form.dawidolko.pl/mail.php`, not to a local server. GitHub Pages cannot run PHP, so the handler is hosted separately.

**Where do the newer portfolio site's projects come from?**
From `data/projects.json` and `data/media.json` here. Change the data in this repository, then sync it in the portfolio repository.

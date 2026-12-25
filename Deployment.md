# Deployment

## Hosting

The repository has no GitHub Actions workflow. GitHub Pages serves the committed files as they are, and [`CNAME`](https://github.com/dawidolko/dawidolko.pl/blob/main/CNAME) in the repository root holds `dawidolko.pl`. Generated files (project pages, `sitemap.xml`, `llms.txt`, `data/media.json`, the prerendered blog) are committed, so nothing is built on deploy.

## Release steps

1. Edit pages, `data/projects.json` or media.
2. Run `npm run generate:projects` (and `npm run prerender:blog` if a blog post changed).
3. Run `npm test`.
4. Commit and push to `main`.

## Contact form

The pages post the form to `https://form.dawidolko.pl/mail.php`, a separate PHP host. The `mail.php` in this repository is that handler; it uses PHP's `mail()` and is not executed by GitHub Pages.

![Contact page with a form and social media links](https://raw.githubusercontent.com/dawidolko/dawidolko.pl/main/docs/screenshots/contact.webp)

## Environment variables

None. The scripts read no environment variables and there are no secrets in the workflow (there is no workflow).

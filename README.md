# Ayesha Kidwai — academic and literary website

Static website for GitHub Pages. The site is built from plain HTML, CSS and assets; no build step is required.

## Publish

The included workflow (`.github/workflows/pages.yml`) deploys the repository root to GitHub Pages whenever a commit is pushed to `main`.

In the GitHub repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The workflow will then publish the site automatically.

## Site sections

- Home
- About
- Research
- Teaching
- Translations
- Writing & Public Life
- Downloads & Resources
- Archive

The full academic CV is bundled in `assets/`. Many other linked files remain hosted at Humanities Commons; verify those links before launch. The unpublished “Odds and Ends Blog” draft is excluded.

## Local preview

Open `index.html` in a browser, or run a local static server from this directory:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

# MasterBuilder.ai

A public research notebook on **AI for the physical world** — architecture, engineering,
construction, robotics, infrastructure, manufacturing, and the next generation of tools for
making real things.

Plain static HTML + one CSS file. No build step, no dependencies.

## Structure

| File | Purpose |
|------|---------|
| `index.html` | Homepage (hero, core idea, areas of exploration, featured essay, about, contact) |
| `thesis.html` | The founding essay, *The Master Builder Thesis* |
| `notebook.html` | Index of essays / build logs |
| `styles.css` | Shared dark theme stylesheet |
| `CNAME` | Custom domain for GitHub Pages (`masterbuilder.ai`) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (skip Jekyll) |

## Preview locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Add a new essay

1. Copy `thesis.html` to e.g. `my-essay.html` and replace the article content.
2. In `notebook.html`, duplicate the `<a class="entry">` block at the top of the list and
   point it at the new file.

## Deploy

The site is served by GitHub Pages from the `main` branch root. Push to `main` and Pages
rebuilds automatically. The custom domain is set via the `CNAME` file plus DNS records at the
domain registrar.

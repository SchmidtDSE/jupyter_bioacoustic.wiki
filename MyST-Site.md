# MyST Site

The documentation site is built with [MyST Markdown](https://mystmd.org) and deployed to GitHub Pages.

---

## Deploying to GitHub Pages

GitHub Actions is the recommended approach. It builds and deploys automatically on every push — no local build or branch management needed.

### 1. Generate the workflow

```bash
pixi run -e mystmd myst init --gh-pages
```

This creates `.github/workflows/deploy.yml` (or the name you choose). It will ask:
- Which branch to deploy from (e.g. `main`)
- The workflow filename

### 2. Enable GitHub Pages

In your repository: **Settings → Pages → Build and deployment → Source → GitHub Actions**.

### 3. Set `BASE_URL`

The generated workflow includes:

```yaml
env:
  BASE_URL: /${{ github.event.repository.name }}
```

This is correct for project sites served at `<org>.github.io/<repo>`. If using a custom domain at the root, change to `BASE_URL: ''`.

### 4. Push

```bash
git add .github/workflows/deploy.yml
git commit -m "add gh-pages deployment"
git push
```

The site will be live at `https://schmidtdse.github.io/jupyter_bioacoustic/` after the action completes.

---

## Local Preview

```bash
pixi run -e mystmd myst start
```

---

## Why GitHub Actions (not manual branch deploy)

The manual approach (`myst build --html` → push `_build/html` to a `gh-pages` branch) works but has downsides:

- Must rebuild and force-push locally for every change
- Easy to forget or push stale builds
- The `gh-pages` branch accumulates large HTML/asset diffs
- MyST's `myst init --gh-pages` generates a working workflow in seconds

With GitHub Actions the site stays in sync with `main` automatically.

---

## Project Structure

```
myst.yml                  # site config, table of contents, metadata
myst/
├── main.md               # landing page
├── styles.css            # custom styles
└── sections/
    ├── overview.md
    ├── examples.md
    ├── visualizations.md
    ├── form-examples.md
    ├── annotations.md
    ├── audio-io.md
    ├── install.md
    └── params.md
demo/                     # notebooks included via toc
assets/                   # logos, favicon, screenshots
```

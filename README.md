# HEARM

## Quarto website (scaffold)

This repository includes a minimal Quarto website scaffold. The following files and configuration were added:

- `_quarto.yml` — site configuration and navbar
- `index.qmd`, `about.qmd` — sample pages
- `.github/workflows/quarto.yml` — GitHub Action to render and publish the site to GitHub Pages

Quick steps to run and publish locally:

1. Install Quarto: visit https://quarto.org/ and install the latest release for your OS.
2. Preview the site locally:

	```powershell
	quarto preview
	```

3. Build (render) the site locally:

	```powershell
	quarto render
	```

4. The GitHub Action will build and push the generated site (in `_site/`) to the `gh-pages` branch on push to `main`.

Notes:

- Replace `site-url` in `_quarto.yml` with `https://<your-github-username>.github.io/HEARM/` once you know your GitHub username.
- You can further customize theme, layout, and navbar in `_quarto.yml` and add pages (`*.qmd`).

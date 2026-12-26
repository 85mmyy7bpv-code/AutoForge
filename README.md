# AutoForge

AutoForge is a free, browser-based car customization project hosted with GitHub Pages. It is designed to work in current desktop and mobile browsers, including Safari on macOS.

## Website

Once GitHub Pages is enabled for this repository, the site is published at:

https://85mmyy7bpv-code.github.io/AutoForge/

## Current project data

- **99 manufacturer listings** in `data/brands.json`.
- **63 makes with model data** in `data/vehicle-catalog.json`.
- **910 model entries** currently listed, with year ranges for the configurator.
- Model-year and make data is expanding; a manufacturer listing does not mean every model or year has been added yet.
- The current car preview is an illustrative 2D configurator. Accurate, interactive 3D vehicle models and licensed parts are a later development stage.

## GitHub Pages setup

1. Open **Settings → Pages** for this repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Pushes to `main` automatically validate the page and JSON catalog, then deploy the site.
4. The workflow can also be started manually from the repository's **Actions** tab.

## Project files

- `index.html` — site interface and browser-side configurator.
- `data/brands.json` — manufacturer directory.
- `data/vehicle-catalog.json` — model names and production-year ranges.
- `.github/workflows/pages.yml` — validation and GitHub Pages deployment.

No framework, package install, paid hosting, or build command is required.

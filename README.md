# Ron's Work

A responsive portfolio focused on practical digital systems, workflow design, web interfaces, and visual communication.

## Overview

This site presents selected projects, working prototypes, visual work, professional background, and contact information. Project status is described clearly so prototypes are not presented as official client, institutional, or commercial deployments.

The portfolio is designed as a static site and can be published directly with GitHub Pages.

## Publish

Upload the contents of this folder to the root of the GitHub repository and keep `index.html` at the repository root.

The project includes:

- `.nojekyll`
- `index.html`
- `styles.min.css`
- `styles.refined.css`
- JavaScript modules
- privacy and 404 pages
- favicon and app icons
- Open Graph image
- `robots.txt` and sitemap
- resume PDFs
- project media and supporting assets

## Local validation

Run:

```bash
python3 scripts/build_css.py
python3 scripts/validate_site.py
```

Or:

```bash
npm run build
```

The validation scripts check local references, duplicate HTML IDs, JavaScript syntax, production CSS generation, and other launch requirements.

## Project intake

The site can use the email fallback when no secure form endpoint is configured.

`site-config.js` contains the public contact and site settings. Keep private credentials, API keys, tokens, and secrets out of the repository.

## GitHub Pages

For a static deployment, GitHub Pages can publish from the repository root on the `main` branch.

## Notes

- The main brand link opens the Ron's Work landing page.
- The hero keeps its interactive visual effect while remaining responsive.
- The primary hero action is **View selected work**.
- Navigation is intentionally minimal and responsive across desktop, tablet, and mobile layouts.
- The shared Ron's Work favicon/logo is used as the navbar brand mark.
- Nanay OS and the RMC Applicant Assessment project include external video links that open in a new tab.

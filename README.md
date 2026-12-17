# riverar9.github.io

Personal site of Richie Rivera: a single long-scroll page (experience, public projects, education, a "Beyond work" section with a flight map, a ride clip and short notes, contact), plus a print stylesheet so Ctrl+P produces a clean resume.

## How it is built

Plain HTML and CSS, no framework, no build step. There is no package manager. The whole page is `index.html`, one stylesheet (`assets/css/site.css`, native CSS layers and custom properties) and one small inline `<script type="module">` at the end of `index.html` (theme toggle, scroll spy, once-only reveals, copy-email, ride-clip play button, reveal-everything-and-open-`<details>` for print). There are no loose `.js` files, no CDNs, no analytics and no third-party requests at runtime. With JavaScript off the page is fully readable and navigable and follows the visitor's system light/dark setting.

```
index.html            the page
404.html              GitHub Pages error page (root-absolute asset paths)
assets/css/site.css   all styles (tokens, layout, components, print)
assets/fonts/         self-hosted WOFF2 + OFL.txt
assets/img/           WebP images, poster frame, og-image.png
assets/video/         group-ride.mp4 (loads only when played)
resume/Richie-Rivera-Resume.pdf   the resume, unchanged
favicon.ico, icon.svg, apple-touch-icon.png, robots.txt, sitemap.xml, .nojekyll
```

All paths in `index.html` and the stylesheet are relative, so the page also works when `index.html` is opened straight from disk.

## Preview locally

```
python -m http.server 8000
```

then open http://localhost:8000/ (or just double-click `index.html`).

## For AI agents and future maintainers

`AGENTS.md` is a self-contained hand-off: file map, hard rules, design system, runbook, verification checklist, known weaknesses and a prioritized list of next steps. Point any AI coding agent at it first.

## Deploy

Replace, do not merge: in a clone of `riverar9/riverar9.github.io`, first delete the old template files (`index.html`, `css/`, `js/`, `fonts/`, `media/`; keep `resume/` or overwrite it with the copy here), then copy the contents of this folder into the repository root (not any `.git` folder) and publish from the branch root. Old files stay reachable in git history even after deletion. `.nojekyll` stops GitHub from running Jekyll over the files. If the site later moves to a custom domain, update the canonical, Open Graph and JSON-LD URLs in `index.html`, plus `robots.txt` and `sitemap.xml`.

## Fonts

Self-hosted under the SIL Open Font License 1.1 (full text and copyright notices in `assets/fonts/OFL.txt`):

- Instrument Serif (regular and italic), Instrument Serif Project Authors
- Geist (variable), Geist Project Authors
- Geist Mono (variable), Geist Project Authors

The files are the unmodified Latin-subset WOFF2 builds from Fontsource. Metric-matched system fallbacks are declared in the stylesheet so the text does not jump when the fonts load.

## Updating

- "Last updated" lives in the footer of `index.html` and in `dateModified` in the JSON-LD block and `lastmod` in `sitemap.xml`.
- To change the accent or the whole palette, edit the `--accent*`, `--bg`, `--ink*` and `--muted` tokens at the top of `assets/css/site.css`; every colour in the site comes from those tokens.
- If the Open Graph image changes, bump `?v=1` on the two `og-image.png` URLs in `index.html` so social networks refetch it.

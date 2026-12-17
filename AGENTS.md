# AGENTS.md: maintaining riverar9.github.io

Instructions for any AI coding agent (Claude Code, Codex, Cursor, ...) or human who picks this site up. Read this file first, then `README.md`. It is meant to let a fresh session continue where the last one stopped, with no other context.

Owner: Richie Rivera (GitHub `riverar9`). Site: a single-page personal portfolio (experience, public projects, education, a short "Beyond work" section, contact) published with GitHub Pages from the root of this repository. There is no build step.

---

## 1. First five minutes

1. Read this file, `README.md`, then skim `index.html` top to bottom (about 36 KB, heavily structured; section comments mark the major blocks).
2. Preview: `python -m http.server 8000` in the repo root, open http://localhost:8000/ . Opening `index.html` straight from disk also works.
3. Before changing anything, run the checks in section 8 once so you know what "green" looks like.
4. Make small, reviewable commits. Do not reformat or "clean up" unrelated parts; the CSS is deliberately compact.

## 2. File map

| Path | What it is |
|---|---|
| `index.html` | The whole page. Contains the head metadata (title, description, Open Graph, Twitter, JSON-LD), all content, and ONE inline module script (theme toggle, scroll spy, reveal-on-scroll, copy-email, play button, print hook). A tiny blocking script in `<head>` applies the saved theme before first paint. |
| `404.html` | Styled not-found page. Uses root-absolute asset paths (needed at any URL depth). Loads no script. |
| `assets/css/site.css` | All styles, plain CSS with `@layer reset, tokens, base, layout, components, utilities, print`, native nesting and `light-dark()`. About 23 KB raw. |
| `assets/fonts/` | Self-hosted WOFF2: Geist (variable), Geist Mono (variable), Instrument Serif (regular + italic), plus `OFL.txt` (SIL Open Font License; keep it). |
| `assets/img/` | Hero portrait (`portrait-400.webp`, `portrait-800.webp`), flight map light and dark variants, video poster, `og-image.png` (1200x630 social card). |
| `assets/video/group-ride.mp4` | The 7.7 s ride clip. Loads only when someone clicks Play (`preload="none"`). |
| `resume/Richie-Rivera-Resume.pdf` | The resume. Keep this exact path: it is linked from elsewhere. |
| `favicon.ico`, `icon.svg`, `apple-touch-icon.png` | Favicon set. |
| `robots.txt`, `sitemap.xml`, `.nojekyll` | SEO and Pages plumbing. `.nojekyll` stops GitHub from running Jekyll. |
| `AGENTS.md`, `README.md` | These docs. |

Section ids in `index.html`: `top` (hero), `work`, `projects`, `education`, `beyond`, `contact`. Role articles: `verizon-distinguished`, `verizon-principal`, `verizon-consultant`, `aa-reliability`, `aa-planning`. Bullets that the proof strip links to: `b-loader`, `b-42x`, `b-delivery`. Project cards: `capstone`, `citibike`. If you rename an id, update every link and the nav (and the scroll-spy logic in the inline script).

## 3. Hard rules (do not break these)

1. **Content fidelity.** Every factual claim must trace to the owner's resume, to the owner's earlier published site text, or to the owner's public GitHub repositories. Do not invent employers, titles, dates, numbers, tools, names, outcomes or quotes. Reordering, tightening and cutting are allowed; adding facts is not. When something needs a new fact, ask the owner.
2. **No secrets or private data in the repo.** No keys, tokens, passwords, internal hostnames, file paths, ticket numbers or colleague names. No phone number in the HTML. No third-party personal names (for example project co-authors) unless the owner asks.
3. **No tracking, no third-party requests at runtime.** No analytics, fonts from CDNs, embeds, or external scripts. Outbound links are plain `<a>` links only.
4. **No build step, no framework.** Plain HTML and CSS. Keep JavaScript inline in `index.html` and under about 4 KB; everything must still be readable and navigable with JavaScript off.
5. **Accessibility is a requirement, not a polish item.** WCAG 2.2 AA: contrast 4.5:1 for text (3:1 for large text and control borders), visible focus ring on every control, skip link, one `<h1>`, strict heading order, alt text on informational images, `prefers-reduced-motion` respected, viewport meta exactly `width=device-width, initial-scale=1` (never block zoom).
6. **Tone.** Plain and specific. No hype words ("passionate", "results-driven", "cutting-edge", "robust"), no "journey", no emoji, no placeholder text, no `#` placeholder links. Prefer verbs and nouns over adjectives; a number needs a baseline.
7. **Do not mention** job-search status, availability, compensation or the reasons for any job change anywhere on the site.

## 4. Design system (summary)

- **Concept:** a rigorous engineer's notebook. Warm chart-paper ground, one signal-orange accent, serif for voice, mono for instruments.
- **Fonts:** Instrument Serif (H1/H2, big numerals, pull quote), Geist (body and UI), Geist Mono (eyebrows, dates, "Tools & practices" lines). All self-hosted; metric-matched fallbacks keep layout shift at zero.
- **Tokens** live in `@layer tokens` at the top of `site.css`: colours as `light-dark()` pairs (`--bg`, `--surface`, `--surface-2`, `--ink`, `--ink-2`, `--muted`, `--line`, `--line-strong`, `--card-line`, `--accent`, `--accent-strong`, `--accent-tint`, `--on-accent`), a fluid type scale (`--t-2` ... `--t7`) and a fluid spacing scale (`--s-xs` ... `--s-3xl`). Change a token, not individual rules.
- **Palette swaps:** an alternative cobalt or forest palette is a replacement of the colour lines in `@layer tokens` plus the `theme-color` metas (`index.html` and `404.html`), the `TC` map in the inline script, `icon.svg` fills, and re-rendering `og-image.png`. Check every pair for contrast after any change.
- **Layout:** container `min(100% - 2*gutter, 70rem)`; hero is a 7/4 split on desktop; experience is a date column + rail + bullets with a margin-note "Tools & practices" line from 72rem; projects are two featured cards (3 px accent top rule) and two ruled rows; "Beyond work" is a four-tile bento (map, flights, cooking, ride clip) that keeps DOM order equal to visual order. Breakpoints are in `rem` (30, 34, 36, 48, 56, 60, 64, 72).
- **Motion:** only inside `@media screen and (prefers-reduced-motion:no-preference)`; transform and opacity only. Scroll reveals use the `.rv` class; the hidden state applies only under `html.js` and has a CSS-only safety fallback (`rv-safe`, 4 s) that is disabled once the script sets `html.rv-live`. Print forces everything visible.
- **Things that work and must not regress** (verified by independent review): the hero composition, the proof strip numerals, the timeline rail and "now" dot, the 3 px accent focus ring (`::after` outlines on stretched links), the three-state theme toggle with no flash on reload, no-JS and reduced-motion behaviour, the print stylesheet (roles never split, URLs in the contact block), the zero-third-party-request posture.

## 5. Content model (where to edit what)

- **Hero lead, eyebrow, CTAs:** top of `<main>` (`#top`). The lead is the owner's own first-person summary; edit only with the owner's wording.
- **Proof strip** (`ul.impact`): four tiles, each a numeral + caption that links to a bullet id. Every number must also appear in the bullet it links to.
- **Experience:** `ol.employers` > `li.employer` > role `article.role` with `<time>` ranges, bullets, and a `p.stack` line labelled "Tools & practices". The current role has class `now` (orange dot). When the current role changes: remove `now`, set the end date, change present-tense bullets to past tense, and update the hero lead, the proof-strip caption that says "I operate", the JSON-LD and the dates in section 7.
- **Projects:** two `article.card.feature` and two `.prow` rows. Every project claim must be checkable in the linked public repository. Do not link repositories that contain secrets, large third-party files or an empty README; fix the repo first.
- **Education:** two `.edu-row` entries and a `<details>` of coursework highlights.
- **Beyond work:** short, personal, factual. Keep it smaller than any single experience role.
- **Contact:** `mailto:` link plus copy button, GitHub, LinkedIn, resume PDF with type and size in the link text (update "PDF, 84 KB" if the file changes).

## 6. Publish and maintenance runbook

Dated fields to bump on every content change (search for them): footer "Last updated ..." text; `dateModified` in the JSON-LD block in `<head>`; `<lastmod>` in `sitemap.xml`; `?v=` query on `og:image` and `twitter:image` URLs whenever `og-image.png` changes (LinkedIn and others cache previews; re-scrape with the LinkedIn Post Inspector).

Common tasks:

- **Update a bullet or title:** edit in place, keep sentence structure, re-run the fidelity check (section 8).
- **Add a role:** copy an existing `article.role`, give it a unique id, add to the correct employer list, keep date order (newest first), update any `aria-label`s and the print layout still avoids splitting it.
- **Add a project:** copy a `.prow`, link the repo or paper, state the honest scope (co-authored vs solo, academic vs production), tags as plain text. Never add a project whose repo you have not opened.
- **Replace the portrait:** keep a 4:5 crop, export `portrait-800.webp` (800x1000) and `portrait-400.webp` (400x500) at roughly 75 quality, keep `width`/`height` attributes and `fetchpriority="high"`, update `alt`, then re-render `og-image.png` and bump its `?v=`.
- **Regenerate the social card:** render a 1200x630 HTML page (name, role line, portrait, orange accent) in a headless browser and save as `assets/img/og-image.png` (1200x630, under 5 MB, key content 60-80 px from the edges).
- **Change the resume:** replace the PDF at the same path; update the size label in the hero button, the contact row and `404.html`; keep it a text-based PDF (not an image).
- **Custom domain:** add `CNAME`, then update `canonical`, Open Graph URLs, JSON-LD `url`/`image`, `robots.txt` and `sitemap.xml`.
- **Deploy:** replace the repository root contents with this folder (delete old files first; do not merge), commit, push, then check the live URL in a private window: resume download, mail link, GitHub and LinkedIn links, capstone PDF link, a bad URL (404 page), and a social-card preview.

## 7. Items that go stale (check on every visit)

"Present" and present-tense bullets in the current role; the hero lead's employer and title sentence; "I operate" in a proof-strip caption; "Last updated"; `dateModified`; `sitemap.xml` `lastmod`; flight and trip counts in "Beyond work"; the resume PDF (must agree with the site on titles, cities, dates and degree wording; if they disagree, ask the owner which is correct, do not pick one); the outbound repo links (are the repos still public, still accurate, still free of secrets).

## 8. Verification checklist

The original build used a headless-browser harness (not included in this repo). Recreate the checks with whatever you have: Playwright, Puppeteer, Lighthouse, axe-core, `pa11y`, or the browser DevTools. All of these were green at hand-off; they should stay green.

1. **Render matrix:** widths 320, 390, 768, 1024, 1440; light and dark; JavaScript off; reduced motion. Expect zero horizontal overflow, zero broken images, zero console errors or warnings (over http; `file://` shows a harmless font-preload notice), exactly one `h1`, no interactive target under 24 px (44 px preferred).
2. **Contrast:** every rendered text node in both themes at 4.5:1 or better (large text 3:1); lowest known pair is about 4.8:1.
3. **HTML sanity:** unique ids; every `img` has `alt`, `width`, `height`; every internal anchor resolves; every `target="_blank"` link has `rel="noopener"` and a visually hidden "(opens in a new tab)"; no inline `style=` attributes; no external hosts other than the intended outbound links and canonical/OG URLs; JSON-LD parses.
4. **Text-only zoom:** set the root font size to 130%, 150% and 200% at 320, 390 and 768 px: no horizontal overflow; header and primary button wrap; contact email and URLs never break mid-word.
5. **Print:** load the page without scrolling, emulate print media: every `.rv` block opaque, Beyond work hidden, `<details>` open, about 3 US Letter pages.
6. **Keyboard:** Tab through the page: skip link first, visible 3 px ring on every stop, order matches visual order, nothing hidden under the sticky header; theme toggle, copy button, play button and the two `<details>` work with Enter/Space.
7. **Script failure:** make the module script throw on its first line; content must become fully visible within about 5 s.
8. **Fidelity diff:** extract every text node and compare with the previous published version of the site and the resume; every non-verbatim sentence must be a deliberate, owner-approved edit.
9. **Secrets and paths scan:** search the whole repo for keys/tokens, local paths, internal hostnames, phone numbers and email addresses other than the owner's published one.
10. **Weight:** CSS about 23 KB raw (7 KB gzip), inline JS under 4 KB, fonts about 96 KB, page weight about 320 KB at 1440 px excluding the video.

## 9. Known weaknesses and deliberate omissions

- Not tested on real phones, Safari or Firefox (headless Chromium only). Do this first if you have the devices.
- Lighthouse has not been run on the live URL. Run it and record the numbers in this file.
- Browser floor is roughly Chrome 123, Safari 17.5, Firefox 120 because of `light-dark()`, nesting and `@layer`; older browsers lose the colour system. A plain-colour fallback was left out on purpose.
- Text inside stretched-link cards cannot be selected (standard trade-off).
- The impact strip is cramped at 768 px (captions 5-6 lines); a 2x2 layout up to 56 rem would help.
- A 130-150% OS text size on phones makes the sticky header tall; a `ResizeObserver` to track `scroll-padding-top` would fix in-page jumps.
- The ride clip shows other people (third-party likeness). It is the owner's decision whether to keep it.
- Print is about 2.7 pages, not 2.

## 10. Good next steps (prioritized)

**P1: trust and correctness**
1. Reconcile site and resume: job titles, cities, dates, degree wording, tagline. Then regenerate the resume PDF from the same source of truth and keep one canonical copy.
2. Run Lighthouse (mobile) on the live URL and record scores here; add real-device and Safari/Firefox checks.
3. Add a link checker and an HTML validator to CI (GitHub Actions), plus axe and a Lighthouse CI budget (performance, accessibility, SEO at 95+).
4. Move this file's checks into scripts in a `tools/` folder (render matrix, contrast, fidelity diff, secrets scan) so any future agent can run them with one command.

**P2: content that raises the ceiling** (all need new facts from the owner, so ask first)
5. Case studies: one or two short write-ups (context, ownership, options considered, result, what stayed imperfect). Anonymize employer specifics; get the owner's confirmation on what is safe to publish.
6. A plain-English gloss for the most jargon-heavy bullets, and one outcome number per role if the owner can supply a defensible one.
7. Years of experience and a one-line career through-line near the hero, if the owner wants them.
8. Feature newer public projects once their READMEs are strong (title sentence, result, how to run); retire cards whose repos are weak.
9. A "Writing" or "Notes" page with two or three substantive pieces (and an RSS feed); an abandoned blog is worse than none, so only if the owner will maintain it.
10. A text `/resume/` HTML page mirroring the PDF, for parsers and sourcers.

**P3: polish**
11. Per-project pages with their own Open Graph cards and architecture diagrams; a simple inline-SVG diagram per featured project.
12. Compress the ride clip (target under 1 MB) or drop it; add a 600w portrait variant; consider AVIF with WebP fallback.
13. 2x2 impact strip below 56 rem; exact two-page print variant; a plain-colour fallback for old browsers.
14. Dark-mode social card; JSON-LD `knowsAbout` refresh; optional privacy-friendly analytics (only if the owner asks).
15. Custom domain (cleaner on a resume and in search) with the URL updates listed in section 6.

## 11. History

- v1: editorial one-pager built from research (hiring-side expectations, site format, a review of the owner's 13 public repos).
- v2: two independent reviews (hiring/content and UX/visual) applied: print fix, large-text reflow, contact layout, fidelity edits, projects hierarchy, bento re-layout.
- v3: round-2 polish (proof strip above the fold, scroll-spy accuracy, `:target` highlight, mobile lede, card top rule).
- v4: hero portrait changed to the owner's sunset photo (recropped around the subject), cooking line reworded, `AGENTS.md` added.

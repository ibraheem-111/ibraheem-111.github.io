# Agent Guide (Repository Map)

Personal portfolio of Muhammad Ibraheem, served by GitHub Pages from `main`:

- https://ibraheem-111.github.io

Plain HTML and one CSS file. **No build step and no site JavaScript.** The only script on
each page is the GoatCounter analytics tag. Pushing to `main` deploys.

---

## Layout

```
index.html                 Bio (home): headline, profile, education, technical focus,
                           3 newest projects as image cards, interests (running, GoFundMe)
experience.html            Work and research experience
contact.html               Email, GitHub, LinkedIn
styles.css                 All styling for every page (light + dark mode)
favicon.svg
ibraheem-coit-tower.jpeg   Profile photo; also og:image / twitter:image on most pages
robots.txt, sitemap.xml    SEO
.nojekyll                  Serve files as-is (no Jekyll)
projects/
  index.html               All projects, newest first, one card each
  <slug>.html              Case studies (soft-pneumatic-arm,
                           cave-exploration,
                           nl-pick-and-place, nonlinear-peer-aware-cost-estimation,
                           quadruped-rl-2dof-spine)
  assets/<slug>/           Figures, videos and posters for that case study
  assets/thumbs/<id>.jpg   240x180 thumbnail per project card
```

---

## Page structure

Every page is a multi-page site, not a single-page app. Each page has the same shell:

- `<a class="skip-to-content" href="#mainContent">`
- `<div class="layout">` wrapping a `<nav class="top-nav">` with links
  `~/ibraheem`, `bio`, `projects`, `experience`, `contact`. The current page's link carries
  `aria-current="page"`.
- `<main id="mainContent">` holding `<section class="entry">` blocks
- `<footer>` with the `$ echo "© ..."` line

All internal links and asset paths are **root-relative** (`/styles.css`, `/projects/...`).

### Terminal styling conventions

- `<div class="block"><span class="prompt">$</span>command</div>` renders a shell line.
  CSS adds the `ibraheem@website:~` prefix and a blinking caret.
- Expandable cards are `<details class="project-details project-toggle">` with a
  `<summary>` holding `.toggle-num`, `.toggle-title` and `.toggle-meta`.
- Links rows: `<p class="links">`. Unfinished links are `<span class="disabled">github (todo)</span>`.
- Figures: `<figure class="figure">` with `<img>` or `<video poster=...>` and a `<figcaption>`.

### Projects page (`projects/index.html`)

Each project is `<section class="project" aria-labelledby="<id>-title">` with
`<h2 id="<id>-title"><img class="project-thumb" src="/projects/assets/thumbs/<id>.jpg" ...>Title</h2>`,
a `.meta` line, and a `project-toggle` card. Ids: `uam`, `softarm`, `aic`, `cave`, `quadruped`,
`nonlinear`, `nlpp`, `lqr`, `maze`, `swab`. Cards are ordered newest first and numbered `01`, `02`, ...
The `aic` card links to its team project site (`/eee598-aic/`, a separate repo);
`projects/ai-for-industry-challenge.html` only redirects there.
The `uam` card links to the project report (`/aerial-manipulation-leaf-sampling/`, built from
`docs/` in that repo); `projects/aerial-manipulation.html` only redirects there. Its demo link is `#results`.

### Project chips and case-study results

Each project tile shows at most **two** `.chips` items; anything else goes in its
"full details" list. A case study with measured results opens with
`<ul class="result-callout">` (number in `<b>`, label in `<span>`) right after the lead,
followed by a `.callout-note` saying whether the results are simulation or hardware.

### Home page projects block

`index.html` shows `ls ./projects/ --sort=time | head -3`: the **three newest** projects as
`<article class="home-card">` (thumbnail with status label, `NN / course` line, title, one-line
summary, one `.card-stat` result), reusing text and thumbnails from `projects/index.html`.
Update it when a newer project is added. Profile and skill rows use `<dl class="kv">`.

---

## Styling (`styles.css`)

- Theme colours are CSS variables on `:root`: `--bg`, `--panel`, `--text`, `--muted`,
  `--link`, `--border`, `--heading`, `--prompt`, `--host`, `--command`, `--faint`,
  `--figure-bg`, `--grid` (dot-grid background). **Do not hard-code colours in rules**; add or reuse a variable.
- Dark mode is `@media (prefers-color-scheme: dark)` redefining the same variables for a
  terminal look (near-black background, green prompt, blue host, amber links). There is no
  manual toggle.
- Figures and thumbnails sit on `--figure-bg`, which stays light in dark mode so plots stay
  readable. Never invert images.
- Text colours meet WCAG AA in both modes. Re-check contrast if you change a colour.
- One breakpoint: `@media (max-width: 768px)`. Also `prefers-reduced-motion` stops the caret.
- Font: `"Courier New", Courier, monospace`. No web fonts or icon CDNs.

---

## Content rules

From Ibraheem's writing rules (`~/ibraheem_resume/CLAUDE.md`):

- Plain declarative voice. **No em-dashes.**
- Only verified claims. Numbers must come from the project's own results.
- Never blur simulation and hardware. Say which results are simulation.
- Do not publish new aerial-manipulation results or plots without Ibraheem's approval.

---

## Common tasks

### Add a project
1. Add a 240x180 JPEG thumbnail at `projects/assets/thumbs/<id>.jpg` (real project image,
   center-cropped).
2. Add a `<section class="project">` at the top of `projects/index.html` and renumber cards.
3. Optional case study: `projects/<slug>.html` copied from an existing one, assets in
   `projects/assets/<slug>/`, set `og:image`/`twitter:image`, and add it to `sitemap.xml`.
4. Update the three home cards on `index.html`.

### Add a page
Copy the shell from an existing page, add a `top-nav` link on **every** page, add it to
`sitemap.xml`.

### Replace the profile photo
Replace `ibraheem-coit-tower.jpeg` or update its `<img>` in `index.html` and the
`og:image`/`twitter:image` tags on every page that uses it.

---

## Checking changes

- Local preview: `python3 -m http.server 8000` from the repo root, open `http://localhost:8000`.
- Check light and dark mode, at desktop width and at 375 px: no horizontal scroll, no console
  errors, every asset returns HTTP 200.

## Deploying

1. Commit to `main`.
2. `gh auth switch --user ibraheem-111` (the active gh account can flip on this machine).
3. `git push origin main`
4. Wait until `gh api repos/ibraheem-111/ibraheem-111.github.io/pages/builds/latest` shows
   `built` for your commit, then check the live pages.

## Guardrails

- Keep project ids and case-study filenames stable, redirect pages included; other pages link to them.
- Make small, reviewable edits. Avoid reformatting whole HTML files.
- Don't add frameworks, build tooling or site JavaScript without being asked.

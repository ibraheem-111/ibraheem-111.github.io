# AI Coding Agent Instructions

The full guide is [`AGENTS.md`](../AGENTS.md) at the repo root. Read it first; this file is a
summary.

- Static multi-page portfolio on GitHub Pages (`main` deploys). Plain HTML plus one
  `styles.css`. No build step, no site JavaScript (only the GoatCounter tag).
- Pages: `index.html` (bio), `experience.html`, `contact.html`, `projects/index.html`, and
  case studies in `projects/<slug>.html` with assets in `projects/assets/<slug>/`.
- Every page shares the `top-nav` shell, `<main id="mainContent">`, and root-relative paths.
- Terminal look: `.block` shell lines, `<details class="project-toggle">` cards, monospace font.
- Colours are CSS variables on `:root`; dark mode redefines them under
  `prefers-color-scheme: dark`. Don't hard-code colours. Keep text at WCAG AA.
- Project cards on `projects/index.html` have a `.project-thumb` image from
  `projects/assets/thumbs/<id>.jpg`, newest first. The home page shows the two newest.
- Content: plain declarative voice, no em-dashes, only verified claims, always say which
  results are simulation.
- Add new pages and case studies to `sitemap.xml`.

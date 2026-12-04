# Muhammad Ibraheem's Portfolio

Personal site for my work in robotics and autonomous systems:
https://ibraheem-111.github.io

A static, terminal-styled site: plain HTML and one stylesheet, no build step, no frameworks.
It follows the visitor's light or dark system setting.

## Structure

```
index.html            Bio, education, technical focus, two newest projects
experience.html       Experience
contact.html          Contact links
styles.css            All styling (light + dark mode)
projects/index.html   All projects with thumbnails
projects/<slug>.html  Case studies
projects/assets/      Figures, videos and thumbnails
robots.txt, sitemap.xml
```

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Push to `main`. GitHub Pages serves the repo root as-is.

See [`AGENTS.md`](AGENTS.md) for conventions and common edits.

## Contact

- Email: mibrahe5@asu.edu
- GitHub: https://github.com/ibraheem-111
- LinkedIn: https://www.linkedin.com/in/muhammad-ibraheem-robotics/

## License

MIT

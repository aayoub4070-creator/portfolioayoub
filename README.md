# Ayoub Abdaoui — Portfolio

Static two-page portfolio for a Telecommunications graduate with a broad background in software development, networks, cloud computing, IoT, databases, cybersecurity and AI fundamentals.

## Files

- `index.html` — main portfolio with all sections, including working Contact and Activities sections.
- `project.html` — detailed final-year project page.
- `assets/css/styles.css` — shared design system.
- `assets/js/main.js` — navigation, scroll reveal and CV availability check.
- `assets/img/` — optimized portrait and background.
- `assets/favicon.svg`, `robots.txt`, `sitemap.xml` — SEO assets.

## Deploy to GitHub Pages

1. Add all changes, commit and push to the `main` branch of `aayoub4070-creator/portfolioayoub`.
2. In GitHub → Settings → Pages, set **Source** to **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Save and wait for the action to finish.
4. Verify:
   - https://aayoub4070-creator.github.io/portfolioayoub/
   - https://aayoub4070-creator.github.io/portfolioayoub/project.html

## Before sharing with recruiters or collaborators

- **CV:** place the final PDF at `assets/cv/Ayoub-Abdaoui-CV.pdf`. The hero button changes from “CV on request” to “Download CV” automatically when that file exists.
- **Project repository:** `https://github.com/PsychoYass/Leoni-Process-Management` currently returns 404 publicly. Make it public or replace the URL in both HTML files.
- **Certificate images / verification links:** add real files or links only when available, then link them from the Certifications section.
- **LinkedIn:** confirm `https://tn.linkedin.com/in/ayoub-abdaoui-333381386` is the intended profile.
- **Email:** `aayoub4070@gmail.com` was taken from the verified Git commit author of the existing portfolio repository.

## Local preview

From this directory, run `py -m http.server 8000` on Windows (or `python3 -m http.server 8000` on macOS/Linux) and open `http://localhost:8000/`.

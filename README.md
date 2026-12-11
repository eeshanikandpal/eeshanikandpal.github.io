# Eeshani Kandpal — academic website

Static HTML, ready for GitHub Pages. No build tool, database, or subscription required.

## Preview
Open `index.html` in a browser after extracting the ZIP. All six pages use relative links.

## Publish
1. Sign into GitHub and create a public repository named `YOUR-USERNAME.github.io` (replace with your actual username).
2. Upload the **contents** of this folder, not the folder itself. Ensure `index.html` is at the repository root. GitHub web uploads may omit hidden files; add `.nojekyll` as an empty file if needed.
3. In Settings > Pages, choose Deploy from a branch; branch `main`, folder `/ (root)`. Save.
4. Open the URL GitHub displays. See https://docs.github.com/en/pages/quickstart.

## Before publishing
- Review the publication list and dates, including the two entries still marked accepted and the newer papers whose journal dates are not yet listed. Search links are used when exact article URLs were unavailable; replace with DOI/replication links if desired.
- The CV page is a public summary based on the March 2026 CV, not the complete CV. The original CV and private referee information were not included. Review the role dates (the CV lists overlapping CGD/World Bank appointments), then optionally add an approved, updated PDF to the repository and link it from cv.html.
- The homepage portrait currently references the public CGD image URL because the file could not be downloaded in this environment. If you have permission to reuse it, save an approved headshot as `assets/portrait.jpg` and replace the image src in index.html with `assets/portrait.jpg`.
- Verify descriptions of research and teaching. The site deliberately omits unpublished findings and private funding information.
- The writing list is selected, not exhaustive.

## Edit
Open an HTML file on GitHub and click the pencil icon, edit the text, and commit to `main`. `index.html` is the homepage. `research.html`, `publications.html`, `writing.html`, `teaching.html` and `cv.html` are the other pages. Shared CSS is embedded in each page for easy local preview; if you later change the visual theme, update each copy or move the CSS into a shared stylesheet. The publication filters use simple vanilla JavaScript, and the full list is readable without JavaScript.

Sources: March 2026 CV supplied by Eeshani Kandpal; current personal site and CGD profile; linked journal/working paper pages.

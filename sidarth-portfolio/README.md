# M. Sidarthapandian — Personal Portfolio

A responsive, single-page portfolio built with plain HTML, CSS and JavaScript. The content is based on the details in the supplied resume.

## Sections
- Home / introduction
- About
- Web development and computer skills
- Work experience (Media Company; Finance Company)
- Education
- Photography interest / personal gallery
- Strengths and languages
- Contact

## Resume-based content notes
- The resume lists participation in photography and event management at a Media Company.
- The resume lists finance-related work at a Finance Company.
- Company names, job titles, dates and detailed responsibilities were not supplied, so they have not been invented.
- The resume does not list named software projects, so no sample projects are presented as completed work.

## Run locally
Open `index.html` in a browser. No build tools or dependencies are required.

## Before publishing
1. Add a profile photo to `assets/images/` if you want one displayed.
2. Add your own photography to the gallery area and replace the visual placeholders.
3. Replace the LinkedIn, GitHub and Instagram `#` links in `index.html` with your actual profile URLs.
4. Review the included PDF at `assets/resume/resume.pdf`.
5. If you want a more detailed experience section, add the real company names, job titles and dates.

## Publish on GitHub Pages

This repository includes a GitHub Actions workflow that publishes this folder to GitHub Pages whenever a commit is pushed to `main`.

1. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
2. Push a commit to `main` (or run **Deploy portfolio to GitHub Pages** from the **Actions** tab).
3. After the workflow succeeds, visit <https://sidarthapandian.github.io/portfolio/>.

## Tech stack
HTML5 · CSS3 · Vanilla JavaScript

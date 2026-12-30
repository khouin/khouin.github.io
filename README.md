# Academic Research Website (GitHub Pages)

A responsive, multi-page academic portfolio template. All names, citations, projects, talks, institutions and contact details are **fictional placeholders**.

## Before publishing
1. Replace **Dr. Aaron Houin**, initials **AH*, affiliation, biography and research topics in all `.html` files.
2. Replace **all example** publications, patents, projects, and presentations with verified records. Delete any sections that do not apply.
3. Replace generic Google Scholar, ORCID, LinkedIn, GitHub and DOI links with the researcher's exact profile or article URLs.
4. Replace `researcher@example.edu` with a real public contact address.
5. Replace the portrait placeholder in `index.html` with an approved photo. For example, put `portrait.jpg` in `assets/`, then replace the `<div class="portrait-placeholder" ...>...</div>` with `<img src="assets/portrait.jpg" alt="Portrait of Dr. Aaron Houin" class="portrait-photo">`; add `.portrait-photo{width:100%;height:100%;min-height:310px;object-fit:cover;border-radius:17px}` to `assets/style.css`.
6. For a CV PDF, create `files/academic-cv.pdf` and add a link `<a href="files/academic-cv.pdf" download>Download CV (PDF)</a>` on `cv.html`.
7. Review all information and permissions for public distribution, especially publisher PDFs and patent status.

## Publish to GitHub Pages (browser-only)
1. Create a GitHub account for the researcher.
2. Create a **public** repository named exactly `USERNAME.github.io` (replace `USERNAME` with the account username).
3. Upload the **contents of this folder**, not the enclosing folder, using **Add file > Upload files**. Keep `index.html` at repository root.
4. Commit the files.
5. Go to **Settings > Pages > Build and deployment**. Choose **Deploy from a branch**, branch **main**, folder **/(root)**, and **Save**.
6. Visit `https://USERNAME.github.io` after deployment (can take several minutes).
7. Test all navigation links on desktop and phone, then generate a QR code to the final stable URL.

## Editing
Open any HTML file in GitHub, click the pencil icon, edit and **Commit changes**. Site updates publish automatically. Publications page search/filter runs entirely in the browser. No database or paid service required.

## File map
- `index.html` home
- `research.html` research projects
- `publications.html` searchable publication examples
- `patents.html` patents
- `presentations.html` talks and posters
- `cv.html` education, appointments, CV instructions
- `contact.html` email and external profiles
- `assets/style.css` design
- `assets/site.js` mobile menu and publications filtering

This template does not include a real CV, portrait, citations, or QR code because the researcher's information and final URL have not been provided.

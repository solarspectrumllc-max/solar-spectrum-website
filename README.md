# Solar Spectrum website

The public website for Solar Spectrum LLC, at https://solarspectrum.org.

Plain HTML and CSS, with no build step. GitHub Pages serves the `main` branch as it is, so a change merged to `main` goes live within a few minutes.

- `index.html`, `oneiric.html`, `about.html`, `contact.html`: the pages
- `privacy.html`, `terms.html`, `wellness.html`: the legal documents. The Oneiric repository writes these files with `npm run legal-pages`, so change the text there and not here
- `404.html`: shown for addresses that do not exist
- `style.css`, `fonts/`, `images/`: shared styling, the Albert Sans font (SIL Open Font License) and pictures

A `CNAME` file holds the custom domain once it is set in the Pages settings. Do not delete it.

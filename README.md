# BEAC WISE Financial Literacy - Unit 1 (review site)

Open `index.html` (or the GitHub Pages link). Everything is relative-path, so it works from any folder.

## Put it on GitHub Pages
1. Create a repo (e.g. `beac-wise-unit-1`) and push this whole folder.
2. Repo Settings > Pages > Deploy from branch > `main` / root.
3. Share `https://<your-user>.github.io/<repo>/`.

Notes: the repo is ~125 MB (3 PowerPoints, a 30 MB workbook PDF). A GitHub Pages site is reachable by anyone who has the link, so the answer key and the two third-party publisher PDFs will be viewable by them. Remove those from `files/` (and their cards in `index.html`) before a wider release.

## Layout
- `index.html` - the page
- `files/unit-1/` - guide, workbook, answer key, per-lesson PDFs, HTML tools, PPTX
- `assets/slides` - slide images exported from the PPTX files; `assets/thumbs` - PDF previews; `assets/art` - logo + character art
- `favicon.*`, `apple-touch-icon.png`, `og-image.jpg` - tab icon and link-preview image

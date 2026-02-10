# Academic Personal Website

A minimal, single-page academic homepage inspired by [Yedi Zhang's site](https://yedizhang.github.io/).

## Contents

- **index.html** — Main page (Bio, Papers, Blog, Fun)
- **styles.css** — Layout and typography
- **img/** — Put your photo and paper thumbnails here

## Setup

1. **Photo**: Add a headshot as `img/photo.jpg` (or edit `index.html` to use another path). If the file is missing, a placeholder is shown.
2. **Paper thumbnails**: Add images as `img/paper1.png`, `img/paper2.png`, etc., or change the `src` in each `.paper-thumb img` to your own filenames. If an image is missing, the box is shown with a gray background.
3. Edit **index.html** to replace all placeholder text:
   - Your name, title, affiliation, address, email
   - Bio paragraph and advisor links
   - Paper titles, authors, venues, and links (webpage, arxiv, code, talk)
   - Blog and Fun entries (dates and links)

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
cd academic-website
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Deploy

- **GitHub Pages**: Push this folder to a repo, enable Pages, set source to main branch / root (or /docs if you put the site in a `docs` subfolder).
- **Netlify / Vercel**: Drag the folder or connect the repo; no build step needed.

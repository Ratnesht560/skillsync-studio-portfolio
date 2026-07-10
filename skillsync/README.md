# SkillSync Studios — Ratnesh Tiwari

Personal photography & creative portfolio.

## 🚀 Deploy to GitHub Pages

1. **Create a new repo** on GitHub (e.g. `skillsync-studios`)
2. **Add your photos** — create an `images/` folder and add your 10 photos named:
   `photo1.jpg`, `photo2.jpg`, ... `photo10.jpg`
3. Push all files to the repo
4. Go to **Settings → Pages → Source: Deploy from branch → main → / (root)**
5. Your site will be live at `https://yourusername.github.io/skillsync-studios`

## 📁 Folder Structure

```
/
├── index.html        ← main site
├── manifest.json     ← PWA manifest
├── sw.js             ← service worker (offline support)
├── 404.html          ← GitHub Pages redirect fallback
├── .nojekyll         ← prevents Jekyll processing
├── images/
│   ├── photo1.jpg
│   ├── photo2.jpg
│   └── ...           ← add all 10 photos here
└── README.md
```

## 🖼️ Changing Photos

Edit the `images` array in `index.html` (clearly marked with comments):

```js
const images = [
  'images/photo1.jpg',
  'images/photo2.jpg',
  // ... add more
];
```

## ✏️ Customisation

- **Name / Title** — search for `SKILLSYNC STUDIOS` and `Ratnesh Tiwari` in `index.html`
- **Social links** — update the `href` values in the `#contact` section
- **Ambient sound** — replace the audio URL in the script section

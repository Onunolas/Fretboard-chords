# Fret / Forma — GitHub Pages

This standalone export is based on the deployed `index.html` supplied by the site owner. The trainer’s application JavaScript, CSS, content, and layout are unchanged. Only the ChatGPT Sites widget and Cloudflare challenge injection have been removed, and the two root-relative asset references have been made relative so that hosting under `/fret-forma/` works. The original manifest and icon files were not included with the supplied HTML; equivalent local metadata and PNG icons were created using the original inline brand mark. This is an export of the delivered frontend, not a clone of the private Sites repository or a byte-identical copy of its hosting assets.

## Publish on GitHub Pages

1. Extract the ZIP. Create a repository (for example `fret-forma`) at https://github.com/new. A public repository can use GitHub Pages on GitHub Free.
2. Upload the **contents** of this folder into the root of the repository, including `index.html`, `manifest.webmanifest`, all three PNG icons, `README.md`, and `.nojekyll` (a hidden empty file). Do not upload only the ZIP. `index.html` should be visible at the repository root, not inside an extra folder. If the web upload omits `.nojekyll`, use Add file → Create new file and create an empty file named `.nojekyll`.
3. Commit the files to `main`.
4. Go to Settings → Pages → Build and deployment. Choose Deploy from a branch, select `main` and `/(root)`, then Save.
5. After GitHub reports that deployment succeeded, open the URL displayed under Settings → Pages (typically `https://YOUR-USERNAME.github.io/fret-forma/`).
6. On iPhone, open that HTTPS URL in Safari and use Share → Add to Home Screen. The mobile app icon and manifest are included. Offline caching is not provided by a service worker.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Files

- `index.html`: the original trainer, including inline CSS and JavaScript. No build step, npm packages, API key, account or backend required.
- `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`: local Home Screen / web app metadata and icons.
- `.nojekyll`: serves the static files directly.

The app contains 16 chord types in 12 roots, five major/minor CAGED forms, practical variant grips, bilingual note and chord names, fretboard exploration, major/minor scales and pentatonic maps, quizzes, touch-friendly controls, and synthesized plucked-note audio. The existing external lesson links are optional and require internet access. Audio depends on browser Web Audio support and a tap to activate it.

## Updating

Edit `index.html` (and assets when necessary) and commit the changes to the deployment branch. GitHub Pages publishes the updated files. The GitHub copy is independent of the existing ChatGPT Sites deployment; updates do not synchronize automatically. GitHub Pages on a public repository makes the website and its code public. No authentication is included.

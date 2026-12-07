# TURTLE ONE™ by NJNI™ — Product Site

Single-page product site for TURTLE ONE™, NJNI's compact AI-powered aerial robotics platform.

## Files

- `index.html` — the whole site (HTML, CSS and JavaScript in one file, with model-viewer inlined).
- `assets/turtle-one.glb` — the 3D model used in the hero and the product scroll section.
- `.nojekyll` — tells GitHub Pages to serve the files as they are.
- `.github/workflows/pages.yml` — deploys the site to GitHub Pages on every push to `main`.

## Deploy to GitHub Pages

1. Create a new GitHub repository (for example `turtle-one-site`) and push these files to its `main` branch.
2. In the repository, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push a commit to `main` (or run the workflow from the **Actions** tab). The site will be live at `https://<your-user>.github.io/<repo-name>/`.

Pages serves the site from a sub-path, and every asset path in `index.html` is relative, so it works there without changes.

## Before going live

- **Contact form:** the "Request specifications" form only shows a demo message. Connect it to a mailing list or form service (for example Formspree or a CRM endpoint) before launch.
- **Contact email:** the site lists `info@njni.in`.
- **Specifications:** the weight, flight time and range figures are targets, and the thermal sensor value is still to be confirmed. Update them before publishing.
- **Trademarks:** TURTLE ONE™, NJNI™ and HNUMAN™ are shown with the ™ symbol. Confirm the marks and the product name before launch.

## Local preview

Open `index.html` in a browser. The 3D view needs WebGL and loads `assets/turtle-one.glb`, so serve the folder with a local server (for example `python3 -m http.server`) if the model does not load from a file.

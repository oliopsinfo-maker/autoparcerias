# AutoParcerias

A one-page static site for Gonçalo Mendes’s B2B introduction service. Plain HTML and CSS. No build step and no trackers.

Open `index.html` in a browser, or host this folder as-is.

## Change the brand name

The visible name is the `<title>` in `index.html`. The header copies that text. Change it in that one place.

The contact address is `oliops.info@gmail.com`, used as a `mailto:` link.

## Language

English is the default. **PT** switches the page to European Portuguese. The choice is stored only in this browser (`localStorage`). Nothing is sent to a third party.

## Deploy on GitHub Pages

The site is the repository root: `index.html`, `styles.css`, and an empty `.nojekyll` file so GitHub Pages serves the files directly.

1. Create a public repository and push this folder to the `main` branch, with the files at the root.
2. Enable Pages from `main` and the `/` (root) folder. With the GitHub CLI, after the push:

   ```bash
   gh api --method POST repos/OWNER/REPO/pages \
     -f "source[branch]=main" \
     -f "source[path]=/"
   ```

   Or in GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)`**.
3. The site is published at `https://OWNER.github.io/REPO/`.

There is no build command and no environment configuration.

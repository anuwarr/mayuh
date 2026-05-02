# Coming soon site (GitHub Pages)

Static HTML/CSS (plus a tiny script for the footer year). No build step—push and enable Pages.

## Enable GitHub Pages

1. Create a repository on GitHub and push these files to the default branch (for example `main`).
2. Open the repo on GitHub: **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose your branch (`main`) and folder **`/ (root)`**, then save.

Your site will be available at:

- **Project site:** `https://<username>.github.io/<repository>/`
- **User/org site:** name the repo `<username>.github.io` (or `<org>.github.io`) for `https://<username>.github.io/`

### Using the `/docs` folder instead

Move `index.html`, `styles.css`, `script.js`, and any assets into a `docs/` folder in the repo. In **Pages**, select branch **`main`** and folder **`/docs`**.

### Optional: disable Jekyll

If you later add files Jekyll might process unexpectedly, add an empty `.nojekyll` file at the root of the published folder (repo root or `docs/`).

## Customize

| What | Where |
|------|--------|
| Company name, copy, links | `index.html` |
| Colors, fonts, spacing | `:root` variables in `styles.css` |
| Page title and social previews | `<title>`, `<meta name="description">`, `og:*` and `twitter:*` tags in `index.html` |
| Canonical / share URL | Set `content` on `<meta property="og:url" />` to your live site URL |
| Contact | Change `mailto:` and `href` on the hero buttons |

Optional: add `favicon.ico` (and `apple-touch-icon.png`) in the published root and link them in `<head>`.

## Local preview

Open `index.html` in a browser, or run a static server from this folder (for example `npx serve .`) if you prefer checking asset paths.

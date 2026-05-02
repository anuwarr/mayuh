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

### Custom domain (`mayuh.net`)

This repo includes a [`CNAME`](CNAME) file so GitHub Pages can serve the site at **https://mayuh.net/** after DNS is configured.

1. On GitHub: **Settings → Pages → Custom domain**, enter **`mayuh.net`**, click **Save**. (If it already matches the `CNAME` file after you push, you’re set.)
2. At your domain registrar (where `mayuh.net` was bought), add DNS records:

**Apex (`mayuh.net` → GitHub Pages)** — create **four** `A` records for `@` (or the bare domain):

| Type | Name / Host | Value |
|------|----------------|--------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

Optional IPv6: four `AAAA` records for `@` → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` ([GitHub Pages DNS](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)).

**Recommended:** add **`www`** so GitHub can redirect cleanly:

| Type | Name / Host | Value |
|------|----------------|--------|
| CNAME | `www` | `anuwarr.github.io` |

Use your real GitHub username in place of `anuwarr` if it differs. Do **not** put the repository name in the CNAME target.

3. Wait for DNS (often minutes, up to 24 hours). In **Pages**, enable **Enforce HTTPS** when GitHub offers it.

Official reference: [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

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

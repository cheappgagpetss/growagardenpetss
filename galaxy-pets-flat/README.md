# Galaxy Pets — Turnkey GitHub Pages Site

**No edits needed.** This site automatically routes “Buy Coins” and “Level Up” requests to **GitHub Issues** in the same repository that hosts the site on GitHub Pages.

## Publish
1. Create a new **public** repo (e.g., `galaxy-pets`) and upload:
   - `index.html`
   - `favicon.svg`
   - `.nojekyll`
   - `README.md`
   - `LICENSE`
2. Go to **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: `main` and **/(root)**
3. Open your site at: `https://<your-username>.github.io/<repo-name>/`

## How contact works (no configuration)
- On **Buy Coins** and **Level Up** pages, the button dynamically builds a URL like:
  `https://github.com/<username>/<repo>/issues/new?...`
- This only activates when the site runs on `https://<username>.github.io/…`. Locally you’ll see a disabled button message until you publish.

## Customize later (optional)
- Pet list and prices are inside the `petsPage()` function in `index.html`.

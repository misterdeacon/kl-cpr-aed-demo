# KL CPR AED Fun Run 2027 (KLCAR 2027) - info website

Single-page static site (no build step). Everything, including images, is inside `index.html`.

## Deploy on GitHub Pages
1. Create a new GitHub repository (e.g. `klcar-2027`), set to Public.
2. Upload `index.html`, `.nojekyll` and `README.md` to the repository root.
3. Go to Settings > Pages. Under "Build and deployment", set Source to "Deploy from a branch", Branch `main`, folder `/ (root)`, then Save.
4. After about a minute the site is live at `https://<your-username>.github.io/klcar-2027/`.

## Things to edit (search in index.html)
- `FORM_URL`: the Google Form link used on the Borang page. Use the public link ending in `/viewform?embedded=true`, not `/edit`.
- `REG_URL`: optional external registration link. If empty, the Daftar button goes to the Borang page.
- Dates for the countdown and registration status: `EVENT`, `REG_OPEN`, `REG_CLOSE`.
- Page text lives in the `<section class="view" ...>` blocks; the FAQ list is the `FAQS` array.

## Notes
- Pages use hash links (`#aktiviti`, `#borang`, ...), so no server routing is needed.
- Fonts load from Google Fonts; the page falls back to system fonts offline.
- The original proposal is marked SULIT/DERAF. Budget figures were intentionally left out.

# GUNSS

A framework-free, static landing page for GUNSS. It is designed to deploy directly to GitHub Pages, Netlify, or any static host.

## Updating content

All public content is loaded at runtime from `data/`:

- `projects.json` — project cards and links
- `premium.json` — premium release cards
- `stats.json` — the three hero statistics
- `settings.json` — social links, support link, UPI ID, and version

Edit these JSON files, push the changes, and the deployed site will use the updated content. Add project imagery to `assets/images/` and point the project's `image` field to it.

## Local preview

Use a local server (JSON fetches do not work from a direct `file://` URL):

```powershell
py -m http.server 8000
```

Then open `http://localhost:8000`.

# Deploy

This folder is the thing you host. It contains the finished `index.html` and
everything it needs — nothing from `research/` or dev scratch. It works on any
static host; GitHub Pages and Cloudflare Pages are the two defaults.

## Before you push
1. Copy the finished app from `../build/index.html` to `./index.html`.
2. Copy real icons into `./assets/` (`icon-180.png`, `icon-192.png`, `icon-512.png`).
3. Set the real name, description, `start_url`, and `theme_color` in `manifest.webmanifest`.
4. Update `README.md` (this is the public one), and set the year/owner in `LICENSE`.

## GitHub Pages
1. Create a repo, push the contents of **this** folder to the root of `main`.
   (`.nojekyll` is included so Pages serves files/folders starting with `_` correctly.)
2. Repo → Settings → Pages → Source: `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. Live at `https://<user>.github.io/<repo>/` within a minute or two.
4. Custom domain? Put it in the `CNAME` file (rename `CNAME.example`) and set DNS.

## Cloudflare Pages
1. Push this folder to a repo (as above), or drag-and-drop it in the Cloudflare dashboard.
2. Pages → Create project → connect the repo.
3. Build command: **none**. Build output directory: `/` (root). Framework preset: **None**.
4. Deploy. Live at `https://<project>.pages.dev`, custom domains added in the dashboard.

## Sanity check before calling it done
- Opens with no console errors, offline (after first load) still works.
- "Add to Home Screen" on iOS shows the right name and icon.
- Export/import (if the app stores real user data) round-trips.

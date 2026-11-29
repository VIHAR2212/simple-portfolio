# Vihar Makwana | Portfolio

A one-page portfolio with a live WebGL background (retro ribbons and discs).
It is a plain static site: one `index.html`, no build step, no dependencies.

## Deploy on Cloudflare Pages
1. Push this folder to a new GitHub repo.
2. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git.
3. Pick the repo, then set:
   - Framework preset: None
   - Build command: (leave empty)
   - Build output directory: `/`
4. Save and Deploy. You get a `*.pages.dev` link.

## Run locally
Open `index.html` in a browser, or run `npx serve`.

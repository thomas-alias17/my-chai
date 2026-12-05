# My Chai

A home-screen web app (PWA) for making chai at home in Japan. It holds 100 chai recipes from around the world, each adapted from a published recipe, suggests the three that best fit your taste (spice, sweetness, milk, caffeine), and shows which online shops in Japan sell each spice. Every spice has its own page. English at `/`, Japanese at `/ja/`.

Live site: https://www.chaijapan.com

## How it works

**Deploy.** A push to `main` triggers a Cloudflare Workers build. Cloudflare uploads `site/` (one `index.html` with inline CSS and JS, icons, manifest, `_redirects`, `_headers`) as static assets. Nothing is built.

**Visit.** The browser gets `index.html` from Cloudflare. The script fetches `data.json` from `https://raw.githubusercontent.com/thomas-alias17/my-chai/main/data.json` and renders the recipes, shops and spice pages. Preferences, skipped recipes and the theme are kept in `localStorage`.

**Data update.** A weekly Claude scheduled task re-checks a few shops (page, shipping, products, rating) and commits `data.json` to `main`. The site shows the change within about 5 minutes, without a deploy.

## Files

- `site/index.html`: the whole app.
- `data.json`: ingredients, stores and recipes.
- `routine-refresh.txt`: instructions for the weekly scheduled task.
- `wrangler.jsonc`: Cloudflare Worker config.

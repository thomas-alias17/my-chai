# My Chai

PWA that suggests chai recipes for the user's taste and shows where to buy each spice online in Japan. EN at `/`, JA at `/ja/` (same `site/index.html`; the JS swaps text by path). Host: https://www.chaijapan.com.

## Core values

- Costs nothing beyond the domain and Claude Pro: Cloudflare free plan, public GitHub repo, no APIs, no paid services.
- One request at view time: `index.html` fetches `data.json` from GitHub raw. No libraries, fonts, trackers or build step.
- No overengineering: one HTML file, one data file.
- Public repo: no secrets, no personal data (never write the user's address, station or location anywhere).

## How the pieces fit

- `site/` is deployed by Cloudflare Workers on push to `main` (`wrangler.jsonc`, name `my-chai`). `_redirects` maps `/ja/` to the same file; `_headers` sets a canonical per URL.
- `data.json` at the repo root is read live from GitHub raw, so a data commit is a publish.
- A recipe is shown only if every non-optional, non-pantry ingredient is in some store's `sells`. "For you" filters by milk and caffeine, ranks by spice, sweetness and milk match, then by fewest stores; "Not for me" adds the recipe to `skipped` in localStorage.

## data.json format

`{"checked", "ingredients", "stores", "recipes"}`, UTF-8, indent 1, keys in the existing order.
- ingredient: `id`, `name {en,ja}`, `kind`, `pantry` (bool: any Japanese supermarket), `caffeine` (bool); non-pantry and notable teas also `about`, `chai`, `pairs` (`{en,ja}`), which give them a spice page. Optional `photo` (`src` under `/img/`, `credit`, `license`, `page`): only public domain, CC0, CC BY or CC BY-SA images from Wikimedia Commons, shown with the credit. Ingredients offered in the spice-mix builder also have `dose` (`{n, u}`: starting amount per cup at medium strength; u is pod, cm, tsp, tbsp, pinch, strand, star, leaf or empty for a count).
- store: `id`, `name`, `url`, `maps`, `prefecture`, `supply` (producer | direct-import | specialist), `note`, `rating`, `reviews`, `rating_source` (URL or null), `rating_checked`, `shipping`, `sells` (ingredient ids), `ready` ([`name`, `url`]), `verified`.
- recipe: `id`, `name`, `origin`, `region` (india | south-asia | middle-east | africa | east-asia | americas-europe), `note` (says how it was adapted), `source` (the published recipe), `spice` (mild | medium | strong), `sweet` (none | low | medium | high), `milk` (list of cow | plant | none), `caffeine` (none | low | full), `serves`, `minutes` (total time), optional `overnight` (true when it rests overnight), `ingredients` ([`id`, `amount {en,ja}`, optional `optional`]), `steps {en: [], ja: []}`.

## Store rules

Own online shop shipping across Japan (not Amazon, Rakuten or Yahoo only); prefer producers and direct importers; leave a store out only on a bad signal (rating below 4.0 or clear complaints). Cafes that sell their chai or spices online count. Never log in or get around a login wall, 403, 429 or captcha.

## Scheduled task

`routine-refresh.txt`, weekly, Mondays 06:00 JST. Edit that file and push to change the task.

## Rules

- Never use the em dash character anywhere.
- New recipes must be based on a published recipe whose page loads, rewritten in our own words, with the adaptation stated in `note`.
- When adding a recipe ingredient, add it to `ingredients` first.

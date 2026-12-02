# Used Artifacts™ coming-soon page

This folder is the public landing page served at [usedartifacts.com](https://usedartifacts.com) while the marketplace app in the rest of this repository stays private.

## What it is

A static “Coming Soon” page (HTML plus `logo.webp`). The copy and layout were captured from the live site on 1 December 2026 (America/Chicago). The only intentional edits are:

- the title and heading read **Used Artifacts™**
- the footer line `YouNeeK™ · © 2026 Andrew Gray`

## How it is hosted

It is a **Cloudflare Worker with static assets**, not a Cloudflare Pages project and not the Next.js app.

- Worker name: `usedartifacts-coming-soon`
- Account: Youneekartifacts@gmail.com's Account (`d74b0de637f4d9d9eb3efb9e13142784`)
- The hostname `usedartifacts.com` is attached as a Workers custom domain (production). DNS already has a proxied `AAAA 100::` placeholder for that binding — do not change DNS, Cloudflare Access, or other domains.
- There are no Workers Builds connected to this Worker. Previous releases were uploaded with Wrangler (last production version on 5 November 2026).
- Compatibility date: `2025-01-01`. Assets are served directly (no Worker script or bindings).

## Deploy

From this `landing/` directory, with a Cloudflare API token that can edit Workers on that account:

```bash
npx wrangler deploy
```

Do not add `routes` or a custom domain to `wrangler.jsonc`. The domain binding already exists in the dashboard, and a Wrangler config that lists routes can overwrite dashboard routes.

The coming-soon page also includes a short promo video (`public/promo.mp4`, H.264 + AAC, faststart) and its poster (`public/promo.jpg`), shown under the slogan. The visitor has to press play; the clip does not autoplay.

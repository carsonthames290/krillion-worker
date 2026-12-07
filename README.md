# Krillion Worker

A Cloudflare Worker that embeds the live [Krillion Unlimited game](https://playdaily.org/krillion) from PlayDaily. The game still runs on PlayDaily, and the header has a direct link for opening the game in its own tab. Use the direct link if your browser blocks the embed or if a feature such as sign-in needs a top-level tab.

## Deploy from GitHub

1. In the [Cloudflare dashboard](https://dash.cloudflare.com/), go to **Workers & Pages → Create application → GitHub**, then select this repository.
2. Use `krillion-worker` as the Worker name and leave the build command blank. Use `npx wrangler deploy` as the deploy command.
3. Select **Save and Deploy** and open the `workers.dev` URL Cloudflare gives you.

If you choose another Worker name, change the `name` field in `wrangler.jsonc` to match before deploying. The project requires no environment variables or bindings.

## Run locally

With Node.js 22 or later, run `npm ci` and then `npm run dev`. Open the local URL printed by Wrangler.

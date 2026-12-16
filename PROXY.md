# Setting up the proxy for card identification

Card identification and the AI border check send the card photo to Claude. On GitHub Pages, they do that through a small Cloudflare Worker that you own (`worker.js`). The worker keeps your API key secret.

## 1. Get an Anthropic API key

1. Sign in at https://console.anthropic.com.
2. Add credit under **Billing**. The API is billed separately from a Claude.ai subscription.
3. Go to **API Keys**, create a key, and copy it (it starts with `sk-ant-`).

## 2. Create the worker

1. Sign up for free at https://dash.cloudflare.com.
2. Go to **Compute (Workers)** → **Create** → **Start with Hello World**. Name it something like `card-proxy`, then select **Deploy**.
3. Select **Edit code**, delete everything, paste in the full contents of `worker.js`, and select **Deploy**.
4. Go to the worker's **Settings** → **Variables and Secrets** → **Add**. Choose type **Secret**, name it `ANTHROPIC_API_KEY`, paste your key, and save.
5. Copy the worker's address, for example `https://card-proxy.yourname.workers.dev`.

## 3. Connect the page

Open the checker, go to **Settings** at the bottom of the page, paste the worker address into **Your proxy**, and reload. Upload a card's front: it should now say "Identifying card…" and then show the name, set and number.

## Optional settings

- `POKEMONTCG_KEY` (secret): a free key from https://dev.pokemontcg.io, which raises the daily limit for card lookups and prices.
- `MODEL`: the Claude model to use. The default is `claude-sonnet-5-5`. Use `claude-haiku-5-5` if you want it cheaper and faster, at the cost of some accuracy.
- `ALLOWED_ORIGIN`: set this only if you move the page to another domain.

## Troubleshooting

- **"Couldn't read the card"**: open `https://<your-worker>/lookup?name=Pikachu` in a browser. If it says `origin not allowed`, the worker is running. Then check that `ANTHROPIC_API_KEY` is set and your API account has credit.
- **Nothing happens**: check the proxy address in Settings has no typos and starts with `https://`.

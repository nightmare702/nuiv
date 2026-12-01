# Over 1 / Under 8

Single-file live dashboard for Deriv digit contracts **Over 1** and **Under 8** on the continuous Volatility indices (R_10–R_100 and the 1-second 1HZ indices).

No build step and no dependencies. Digits are taken from the last character of the quote string, not from floating-point math.

## Run locally

Open `index.html` in a browser. The page connects to Deriv's public WebSocket (`app_id=1089`). You need a network connection. There is no API token.

## GitHub Pages

1. Push this repo to the `main` branch with `index.html` at the repository root.
2. On GitHub open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set the branch to **main** and the folder to **/ (root)**.
5. Save. The site is published at `https://nightmare702.github.io/nuiv/`.

## What it shows

Each index card shows the live price, last digit, Over 1 and Under 8 scores (STRONG / WATCH / WAIT), a 0–9 frequency chart of the last 100 ticks, the last 24 digits, and a live STRONG hit-rate. The header lists every contract currently marked STRONG.

The connection sends a ping every 20 seconds, reconnects if the socket is silent for 30 seconds, backs off up to 15 seconds, and resubscribes with fresh history after every reconnect.

## Honesty

Last digits on these indices are independent uniform draws. The page states an 80% base win rate and does not claim an edge. The STRONG hit-rate on each card is the measure that matters.

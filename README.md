# nuiv signal agent

A browser agent for **selected Deriv digit contracts**. It reads live ticks and scores only the contracts listed in [index.html](index.html).

Default selection:

- Markets: 1-second Volatility indices only (`1HZ10V`, `1HZ25V`, `1HZ50V`, `1HZ75V`, `1HZ100V`, `1HZ150V`, `1HZ200V`, `1HZ250V`, `1HZ300V`). The 2-second indices `R_10`–`R_100` are not included.
- Contracts: **Over 1** (loses on last digit 0 or 1) and **Under 8** (loses on 8 or 9)

Data endpoint (no token, no app id):

`wss://api.derivws.com/trading/v1/options/ws/public`

Last digit is the last character of `quote.toFixed(pip_size)`. Digits on these indices are independent draws. The agent does not have a guaranteed edge. The STRONG hit-rate on each card is the measurement.

## How the other repos fit

Do not copy those repositories into this one. Use them as references:

| Repo | Role here |
|---|---|
| [f/prompts.chat](https://github.com/f/prompts.chat) | Wording for the signal explanation prompt, if you add a language model later |
| [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) | Optional OpenAI-compatible endpoint to *explain* a signal. It must not invent the price or the digit |
| [open-free-llm-api/awesome-freellm-apis](https://github.com/open-free-llm-api/awesome-freellm-apis) | Catalog if you pick a different free chat endpoint |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Patterns for an agent loop: observe ticks, score, then act |
| [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | Persona style. The local role is `agent/signal-analyst.md` |
| [henryalouf/ruflow](https://github.com/henryalouf/ruflow) | Too large to vendor. Borrow the idea of a skill file, not the corpus |

The scoring rules live in the page, not in a model. A language model may narrate a STRONG signal. It may not override the digit math.

## Pages

Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

Site: https://nightmare702.github.io/nuiv/

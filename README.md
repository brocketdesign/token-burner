# 🔥 token-burner

A joke web app that looks like VS Code and shows, live, how much money you're
"spending" per token while chatting with an AI agent — visualized as a growing
pile of cash. Calibrated to real **Claude Opus 4.8** pricing:
**$5.00 / 1M input tokens, $25.00 / 1M output tokens**.

## Run it

```sh
cd token-burner
python3 -m http.server 8000
# open http://localhost:8000
```

(Any static file server works — it's plain HTML/CSS/JS, no build step.)

## What you'll see
- A fake AI agent chat streaming gibberish tokens.
- A live counter of total dollars incinerated + burn rate ($/sec).
- Bills, coins, cash wads & money bags raining down and piling up.
- A **"Spawn 100 agents"** button that multiplies the burn rate — click it
  repeatedly to make the pile explode.

## Assets
The money sprites and robot mascot in `assets/` were generated with the
xAI image model on pure-black backgrounds, then composited in-browser with
`mix-blend-mode: screen` so they glow on the dark VS Code theme.

## 🔌 Idea: wire it up to real, live numbers

Right now every number is **simulated** — the token stream is gibberish and the
cost is extrapolated from Opus 4.8's published rates ($5.00 / 1M input,
$25.00 / 1M output). It would be much cooler to drive the animation from
**actual API usage** so the pile grows from real spend. Some ways to do that:

- **Real Claude streaming** — replace the gibberish generator with live
  `client.messages.stream(...)` calls (Anthropic SDK) and increment the counter
  from the real `usage.input_tokens` / `usage.output_tokens` returned on each
  response. The pile would then reflect tokens you genuinely burned.
- **Token counting** — use the `/v1/messages/count_tokens` endpoint to price a
  prompt *before* sending it, so the HUD can show a cost estimate up front.
- **Org-wide usage** — pull aggregate spend/usage from the Anthropic Usage &
  Cost APIs (or your billing dashboard) and feed the day's real total into the
  counter, so "Total Incinerated" is your actual bill.
- **Any metered API** — the same pattern works for any provider that returns
  per-request usage; map `cost_delta` → "spawn N money sprites".

> ⚠️ Don't put API keys in this static front-end. Add a tiny backend/proxy
> (or serverless function) that holds the key, calls the API, and streams just
> the `{ tokens, cost }` deltas to the page over SSE/WebSocket.

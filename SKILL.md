---
name: openrouter-zdr-routing
description: Choose an OpenRouter preferred_min_throughput speed floor by benchmarking speed vs projected monthly cost with ZDR routing, then write it into the model's routing config. Use when the user wants a model faster without overpaying, asks which speed floor to set, or wants the speed/cost trade-off across OpenRouter's ZDR endpoints.
license: MIT
compatibility: Requires Python 3 and OPENROUTER_API_KEY in the environment.
---

# OpenRouter ZDR speed floor

A speed floor asks OpenRouter for endpoints that run at least that fast (p50/p90 throughput)
without pinning one provider. This skill measures what each floor costs and buys, then writes
the chosen floor into the model's routing config with ZDR intact.

```text
model ID ─ bench floors ─ table + chart ─ user picks letter ─ edit routing ─ verify ─ reload
                            ▲ you stop here until the user confirms
```

## 1. Benchmark the floors

```bash
python3 scripts/speed_floor_bench.py --model <author/slug> \
  --floors baseline,150:100,200:130,230:145,240:148,250:150,300:180 --n 20 --plot /tmp/speed-floor.html
```

Needs `OPENROUTER_API_KEY` in the environment (stdlib Python 3 only).

| Flag | Effect |
| --- | --- |
| `--floors` | comma list of `p50:p90` pairs plus `baseline` for no floor (default `baseline,150:100,200:130,230:145,240:148,250:150,300:180`); the default pair 230/145 and 240/148 brackets the usual price cliff |
| `--n` | probes per floor, default 20 — fewer than ~15 is noise |
| `--mix fresh:cached:out` | override the assumed token mix; default is a cache-heavy coding-agent month (18.5M fresh / 676M cached / 4.5M out) scaled to 699M tokens |
| `--plot PATH` | write a self-contained HTML/SVG scatter plus legend table; the same run saves `PATH.json` |
| `--from-json PATH.json` | re-render the table/chart from a saved run without probing |
| `--json` | machine-readable output |

The table prints, per floor: `id` (A, B, C…), setting, median and p10 tokens/s, billed $/M on the
probe prompt, projected $/month at the token mix, and the top providers. The chart labels each
dot with a letter badge beside it (leader line when offset), plots cost on a log axis and keeps
every badge collision-free, so the user can answer "set it to B"; the full setting and $/month
are in the legend table under the plot.

**How the monthly figure is computed.** Each probe's `usage.cost` is matched against every price
tier the serving provider offers for that model, so a floor that lands on a provider's `/fast`
tier is priced at the fast tier (the main pricing trap — list-price ranking understates fast
tiers 5–10×). The matched tiers are then applied to the assumed token mix.

## 2. Pick the floor

Decision rule: the cheapest floor whose median *and* p10 clear the speed the user wants, without
the provider mix collapsing onto one fast tier. Projections swing run to run — read the range bar
(the cheapest-to-priciest tier that served probes), not one dollar figure.

When the table shows a steep price jump between two adjacent floors, do not interpolate: run the
bench again with a floor or two between them to find where the cliff starts. On DeepSeek 1214
every floor from 200/130 through 230/145 sat on one ~$8–12 plateau at ~300 t/s; the cliff sat
between 230/145 and 240/148, which turned a $11.50 bill into $20 for ~15% more speed.

## 3. Write it into the routing config

The routing object is OpenRouter's `provider` object — it goes on the request or the model entry,
not on the account:

```json
"provider": {
  "zdr": true,
  "data_collection": "deny",
  "preferred_min_throughput": {"p50": 150, "p90": 100}
}
```

Harness-specific placement:

- **pi**: `compat.openRouterRouting` on the model entry in `~/.pi/agent/models.json` (per-model):
  ```json
  "models": [{
    "id": "deepseek/deepseek-v4.1-flash-1214",
    "compat": {"openRouterRouting": {
      "zdr": true, "data_collection": "deny",
      "preferred_min_throughput": {"p50": 150, "p90": 100}
    }}
  }]
  ```
- **Raw OpenAI-compatible client**: include `provider` in the chat-completions request body
  (extra body for SDKs that don't type it).
- **Custom-provider configs** that merge an `extra_body.provider` object apply it provider-wide
  to every model on that provider — probe the other models before enabling it there.

Keep the rest of the config untouched; merge with `jq`/Python, never blind-edit. The floor is
soft: endpoints below it stay as fallback, so a model with no fast endpoint still routes
normally. `sort: "throughput"` is the harder, pricier alternative; a floor is preferred when cost
matters.

## 4. Verify

Reload the harness, then confirm the floor is active by checking which upstream serves a fresh
session. OpenRouter sticks follow-up requests to the provider holding the warm prompt cache, so a
running session keeps its provider — compare new sessions, not mid-session calls.

## Notes

- Re-run the bench when the primary model changes; the best floor depends on that model's
  provider spread and price tiers.
- ZDR + `data_collection: deny` stay in the same routing object; a floor narrows the eligible
  set, it does not replace the ZDR filter.
- Probes cost money: 20 probes × 4 floors is well under a cent on a flash model, more on a
  premium one.

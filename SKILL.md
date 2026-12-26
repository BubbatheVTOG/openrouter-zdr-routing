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
  --probes-per-floor 20 --current-floor 200:130 --output-html /tmp/speed-floor.html
```

Needs `OPENROUTER_API_KEY` in the environment (stdlib Python 3 only).

| Flag | Effect |
| --- | --- |
| `--floors` | comma list of `p50:p90` pairs plus `baseline` for no floor, or `auto` (default): `clamp(round(sqrt(distinct providers)), 3, 7)` rows sliced evenly from the full ladder — fewer providers, fewer rows |
| `--current-floor p50:p90` (`--current`) | the live floor; marks it (ring on chart, `live` in table and CLI ID column) and adds `vs live` speed%/$ deltas |
| `--budget-usd N` | cap the estimated probe spend (default 0.15, worst-case endpoint prices) by lowering `--probes-per-floor` when needed (min 8); sets 0 to disable |
| `--max-concurrency N` (`--workers`) | probes in flight (default 8; 1 = serial); probes still timed individually — keep 8, >8 measured ~10–15% lower median t/s |
| `--probes-per-floor` (`--n`) | probes per floor, default 20 — fewer than ~15 is noise |
| `--token-mix fresh:cached:out` (`--mix`) | override the assumed token mix; default is a cache-heavy coding-agent month (18.5M fresh / 676M cached / 4.5M out) scaled to 699M tokens |
| `--output-html PATH` (`--plot`) | write a self-contained HTML/SVG scatter plus legend table; the same run saves `PATH.json` |
| `--replay-json PATH.json` (`--from-json`) | re-render the table/chart from a saved run without probing |
| `--json` | machine-readable output |

The script prints the estimated probe cost first and lowers `--probes-per-floor` if it exceeds `--budget-usd`.
The CLI table matches the HTML table column-for-column (ID + live, setting, median/p10/p90 t/s,
$/month, provider range, $/100 t/s, vs live, providers, next cheaper, ◆), followed by billed $/M
with top providers and the full provider mix — so a text-only harness with no image/HTML viewer
sees the same decision data as the chart (the chart is self-contained inline SVG, no image tooling
needed to write it; the full variant is in `PATH.json`). The chart labels each
dot with a small letter beside it (halo, collision-checked), vertical provider-range bars, a line
joining settings in speed order, and a log cost axis; the legend table carries median/p10/p90 t/s,
$/month, provider range, $/100 t/s, `vs live` deltas, provider count · top provider, `next cheaper`
floor, and `◆` for Pareto-optimal floors (no cheaper floor is at least as fast). The same letters
let the user answer "set it to B".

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
between 230/145 and 240/148.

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
  premium one. The script prints the estimate up front and caps spend at `--budget-usd` (default
  $0.15) by trimming `--probes-per-floor`; `--floors auto` keeps row count proportional to provider count.

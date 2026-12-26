# openrouter-zdr-routing

![Speed vs monthly cost banner](assets/banner.jpg)

Pick a speed floor for an OpenRouter model with evidence instead of guesswork: benchmark
`preferred_min_throughput` settings, see tokens/sec against projected monthly cost, and keep
zero-data-retention (ZDR) routing intact.

```
model ID ─ bench floors ─ table + chart ─ pick cheapest floor that clears your speed ─ set routing
```

## What it does

- Sends a few tiny requests per floor with
  `provider: {zdr: true, data_collection: "deny", preferred_min_throughput: {p50, p90}}`.
- Records who served each probe, measured tokens/s, and what OpenRouter actually billed.
- Prices each probe at the provider price tier whose expected cost matches the billed cost —
  a floor that lands on a provider's `/fast` tier is priced as fast, not as that provider's
  cheapest endpoint (this is the main trap in comparing floors by list price).
- Projects a monthly bill at a cache-heavy coding-agent token mix (override with `--mix`).
- Prints a table (ID, setting, median/p10 tok/s, billed $/M, $/month, top providers) and can
  write a self-contained HTML/SVG scatter with a legend table (`--plot`).

## Quick start

Requires Python 3 and `OPENROUTER_API_KEY` in the environment. Stdlib only.

```bash
python3 scripts/speed_floor_bench.py --model deepseek/deepseek-v4.1-flash-1214 \
  --floors baseline,150:100,200:130,230:145,240:148,250:150,300:180 --n 20 --plot /tmp/speed-floor.html
```

```
deepseek/deepseek-v4.1-flash-1214 — speed floor bench
20 probes per floor · ZDR on
Mix: default, assumed monthly volume — fresh 18.50M, cached 676M, out 4.50M

 ID  Floor      Speed tok/s     Billed    $/month   Top providers
               median   p10    $/M
 --------------------------------------------------------------------------------------
 A   baseline      203    112   0.1882    $10.29   Ionstream 9, Relace 4, Perplexity 3, +4 more
 B   150/100       272    187   0.3882     $6.61   Perplexity 7, Particle AI 6, Cohere 1, +6 more
 C   250/150       350    220   1.1378    $24.60   Doubleword 5, Crusoe 4, Morph 4, +4 more
 D   300/180       493    338   2.0728    $47.49   Morph 7, Particle AI 7, InferenceNet 3, +2 more
```

(Illustrative run; numbers move with OpenRouter's live routing and your token mix.)

| Flag | Effect |
| --- | --- |
| `--floors` | comma list of `p50:p90` pairs plus `baseline` (default `baseline,150:100,200:130,230:145,240:148,250:150,300:180`) |
| `--n` | probes per floor, default 20 (fewer than ~15 is noise) |
| `--mix fresh:cached:out` | token mix override, scaled to a 699M-token month; default is a cache-heavy coding-agent month (18.5M fresh / 676M cached / 4.5M out) |
| `--plot PATH` | write an HTML/SVG scatter + legend table; also saves `PATH.json` |
| `--from-json PATH.json` | re-render table/chart from a saved run without probing |
| `--json` | machine-readable output |

## Example output

`--plot` writes a self-contained chart next to the table. Rendered example
(open [`docs/example-chart.html`](docs/example-chart.html) in a browser for hover details):

![Speed vs projected monthly cost for deepseek/deepseek-v4.1-flash-1214](docs/example-chart.png)

| ID | speed-floor setting | median t/s | p10 t/s | $/month |
|---|---|---|---|---|
| A | no floor (baseline) | 203 | 112 | $10.29 |
| B | p50 150 · p90 100 | 272 | 187 | $6.61 |
| C | p50 250 · p90 150 | 350 | 220 | $24.60 |
| D | p50 300 · p90 180 | 493 | 338 | $47.49 |

Each letter is one setting and sits as a badge beside its dot (leader line when offset); the
vertical bar is the monthly cost range between the cheapest and priciest tier that served probes;
the cost axis is log-scaled so the cheap end stays readable. The example data is
in [`docs/example-chart.json`](docs/example-chart.json) and can be re-rendered without probing:
`python3 scripts/speed_floor_bench.py --from-json docs/example-chart.json --plot /tmp/chart.html`.

## Reading the result

- **Pick the cheapest floor whose median and p10 clear the speed you want** and whose provider
  mix has not collapsed onto a single fast tier.
- The vertical bar on the chart is the monthly range between the cheapest and priciest tier that
  served probes at that setting — projections swing run to run, so read the range, not one number.
- A floor is **soft**: endpoints below it stay as fallback, so the request never fails on it.
  `sort: "throughput"` is the harder, pricier alternative.
- `preferred_min_throughput` is an OpenRouter routing field. It can be sent per request, set in
  a harness's routing config (e.g. pi's `compat.openRouterRouting`), or applied provider-wide in
  custom-provider configs that merge an `extra_body.provider` object.

## Method notes and caveats

- **ZDR is enforced by the request**, not by a badge: the probes carry
  `zdr: true, data_collection: "deny"`. A floor narrows the eligible set; it does not replace
  the ZDR filter.
- **Price tiers matter**: several providers serve one model at multiple tiers (cheap and
  `/fast`). High floors route to the fast tier, which can cost 5–10× the cheapest endpoint.
  The script matches `usage.cost` against every tier the serving provider offers.
- **OpenRouter API surface can change**: pricing fields, `preferred_min_throughput` percentile
  cutoffs, and the endpoints payload are observed behavior, not a stability guarantee. Check
  https://openrouter.ai/docs before relying on a field.
- Probes cost money: 20 probes × 4 floors is well under a cent on a flash-tier model, more on
  a premium one.
- Token-mix defaults are an assumption, not a measurement of your usage. Override with `--mix`
  from your own token counts (fresh prompt, cached prompt, output).

## Agent skill

`SKILL.md` is written as an agent skill (frontmatter + workflow) so a coding agent can run the
bench, present the table/chart, and write the chosen floor into your routing config. Drop it in
your agent's skills directory. The same workflow is published in
[BubbatheVTOG/pi-config](https://github.com/BubbatheVTOG/pi-config) for pi.

## License

MIT — see [LICENSE](LICENSE).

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
- Prints a CLI table that matches the HTML table column-for-column (ID+live, setting, median/p10/p90
  t/s, $/month, provider range, $/100 t/s, vs live, providers, next cheaper, ◆), followed by billed
  $/M with top providers and the full provider mix; can write a self-contained HTML/SVG scatter
  with the same legend table (`--output-html`).
- **Auto floors**: `--floors auto` (default) scales rows to the model's provider count —
  `clamp(round(sqrt(providers)), 3, 7)` rows, slicing the full ladder evenly — so models with
  few providers do not pay for 7 floor rows.
- **Fast by default**: `--max-concurrency 8` runs probes in flight (each probe still timed individually);
  80 probes take ~8s instead of ~52s serial, with medians within run-to-run noise.
- **Cost-aware**: prints the estimated probe cost before running and trims `--probes-per-floor` (min 8) to stay
  under `--budget-usd` (default $0.15; set 0 to disable).

## Quick start

Requires Python 3 and `OPENROUTER_API_KEY` in the environment. Stdlib only.

```bash
python3 scripts/speed_floor_bench.py --model deepseek/deepseek-v4.1-flash-1214 \
  --floors baseline,150:100,250:150,300:180 --probes-per-floor 20 --current-floor 250:150 --output-html /tmp/speed-floor.html
```

```
deepseek/deepseek-v4.1-flash-1214 — speed floor bench
20 probes per floor · ZDR on
Mix: default, assumed monthly volume — fresh 18.50M, cached 676M, out 4.50M

 ID      speed-floor setting  median t/s  p10 t/s  p90 t/s  $/month  provider range  $/100 t/s  vs live         providers          next cheaper  ◆
 ------  -------------------  ----------  -------  -------  -------  --------------  ---------  --------------  -----------------  ------------  -
 A       no floor (baseline)         194      158      295    $7.86  $3.15-$11.95        $4.04  -41% · -$6.26   8 · Ionstream×5    B · $6.96
 B       p50 150 · p90 100           237      170      311    $6.96  $3.65-$11.25        $2.94  -28% · -$7.16   8 · Doubleword×4   —             ◆
 C live  p50 250 · p90 150           329      274      370   $14.12  $11.25-$51.88       $4.29  —               5 · Crusoe×8       A · $7.86     ◆
 D       p50 300 · p90 180           447      361      545   $45.34  $35.01-$55.36      $10.14  +36% · +$31.22  3 · Particle AI×9  C · $14.12    ◆
 live = current floor; ◆ = not beaten or matched by a cheaper floor on both speed and cost

 Probe billing & provider sample (CLI only):
 ID  billed $/M  top providers
 A      0.1923   Ionstream 5, Ornn 4, Doubleword 3, +5 more
 B      0.2839   Doubleword 4, Relace 4, Cohere 3, +5 more
 C      0.8676   Crusoe 8, Modal 7, Friendli 2, +2 more
 D      2.2151   Particle AI 9, InferenceNet 6, Morph 5
```

(Illustrative run; numbers move with OpenRouter's live routing and your token mix.)

| Flag | Effect |
| --- | --- |
| `--floors` | comma list of `p50:p90` pairs plus `baseline`, or `auto` (default): `clamp(round(sqrt(providers)), 3, 7)` rows sliced evenly from the full ladder |
| `--current-floor p50:p90` (`--current`) | the live floor; marks it (ring on the chart, `live` tag in the table and CLI ID column) and adds `vs live` speed%/cost deltas |
| `--budget-usd N` | cap estimated probe spend (default 0.15, worst-case endpoint prices): prints the estimate, lowers `--probes-per-floor` (min 8) when needed; 0 disables |
| `--max-concurrency N` (`--workers`) | probes in flight (default 8; 1 = serial). Probes are still timed individually; >8 measured ~10–15% lower median t/s, so keep 8 |
| `--probes-per-floor` (`--n`) | probes per floor, default 20 (fewer than ~15 is noise) |
| `--token-mix fresh:cached:out` (`--mix`) | token mix override, scaled to a 699M-token month; default is a cache-heavy coding-agent month (18.5M fresh / 676M cached / 4.5M out) |
| `--output-html PATH` (`--plot`) | write an HTML/SVG scatter + legend table; also saves `PATH.json` |
| `--replay-json PATH.json` (`--from-json`) | re-render table/chart from a saved run without probing |
| `--json` | machine-readable output |

## Example output

`--output-html` writes a self-contained chart next to the table. Rendered example
(open [`docs/example-chart.html`](docs/example-chart.html) in a browser for hover details):

![Speed vs projected monthly cost for deepseek/deepseek-v4.1-flash-1214](docs/example-chart.png)

| ID | speed-floor setting | median t/s | p10 t/s | p90 t/s | $/month | provider range | $/100 t/s | vs live | providers | next cheaper | ◆ |
|---|---|---:|---:|---:|---:|---|---:|---|---|---|---|
| A | no floor (baseline) | 194 | 158 | 295 | $7.86 | $3.15–$11.95 | $4.04 | -41% · -$6.26 | 8 · Ionstream×5 | B · $6.96 | |
| B | p50 150 · p90 100 | 237 | 170 | 311 | $6.96 | $3.65–$11.25 | $2.94 | -28% · -$7.16 | 8 · Doubleword×4 | — | ◆ |
| C | p50 250 · p90 150 *(live)* | 329 | 274 | 370 | $14.12 | $11.25–$51.88 | $4.29 | — | 5 · Crusoe×8 | A · $7.86 | ◆ |
| D | p50 300 · p90 180 | 447 | 361 | 545 | $45.34 | $35.01–$55.36 | $10.14 | +36% · +$31.22 | 3 · Particle AI×9 | C · $14.12 | ◆ |

Each letter is one setting, shown beside its dot; the vertical bar is the monthly provider cost
range; the line joins settings in speed order; the cost axis is log-scaled. The live floor (passed
via `--current-floor`) gets a ringed dot and a `live` row tag. Table columns: p90 observed speed,
`$ / 100 t/s` (value), `vs live` deltas (speed% · monthly $), provider count with the top provider,
`next cheaper` (closest strictly cheaper floor), and `◆` for floors no cheaper floor beats on both
speed and cost. The example data is in [`docs/example-chart.json`](docs/example-chart.json) and can
be re-rendered without probing:
`python3 scripts/speed_floor_bench.py --replay-json docs/example-chart.json --output-html /tmp/chart.html`.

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
- Token-mix defaults are an assumption, not a measurement of your usage. Override with `--token-mix`
  from your own token counts (fresh prompt, cached prompt, output).

## Agent skill

`SKILL.md` is written as an agent skill (frontmatter + workflow) so a coding agent can run the
bench, present the table/chart, and write the chosen floor into your routing config. Drop it in
your agent's skills directory. The same workflow is published in
[BubbatheVTOG/pi-config](https://github.com/BubbatheVTOG/pi-config) for pi.

## License

MIT — see [LICENSE](LICENSE).

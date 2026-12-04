# Search vs. Store — AI app search demand vs App Store rank vs web traffic (US, 2026)

One row per major AI app joining **three independent popularity signals**. Two
cross-sectional US snapshots (**2026-07-01** and **2026-07-26**), 40 curated AI apps each.
Aggregate/derived only — no raw records, no PII. License: **CC BY 4.0**.

- Study + methodology: <https://crawlora.net/blog/search-vs-store-2026?utm_source=github&utm_medium=referral&utm_campaign=search-vs-store>
- Dataset page: <https://crawlora.net/datasets/search-vs-store?utm_source=github&utm_medium=referral&utm_campaign=search-vs-store>
- Living index (daily panel + lead/lag test): <https://crawlora.net/search-vs-store?utm_source=github&utm_medium=referral&utm_campaign=search-vs-store>

## Correction (2026-12-04): use the files ending in `-v2`

The files first published here for 2026-07-01 and 2026-07-26 (those **without** `-v2`) carry
**wrong App Store and Google Play ranks**, and so are wrong in everything derived from them
(`chart_score`, `divergence`, the tier matrix). Apps were matched to chart rows by title or
developer name, so unrelated apps counted: "Google Gemini #1" was Google One, "Udio #11" a
photo-recovery app, and Doubao and Gauth were CapCut. The 2026-07-26 file also counted
per-category chart ranks as overall ranks. A few ratings counts had been taken from other apps
(for example Talkie, Midjourney and Microsoft Copilot); those are blank in the corrected files.

The corrected `-v2` files match apps by store ID. The old files are kept unchanged for reference;
do not use or cite their ranks.

**Withdrawn finding:** earlier versions of this page said App Store rank was the outlier next to
search demand and web traffic, scrambled by distribution rather than demand. The corrected data
does not support that.

## What the corrected 2026-07-01 snapshot shows

- 9 of the 40 apps charted in the US top 100; 31 did not.
- Among those nine, Google search demand and store rank broadly agreed (rank correlation 0.63,
  about 0.47 without ChatGPT). Nine data points: a direction, not a measured effect size.
- None ranked far above its search tier. Character.AI, Grammarly and DeepSeek were searched but
  did not chart (DeepSeek's Google Play standing that day cannot be verified).
- SimilarWeb web visits tracked search demand closely (rank correlation 0.79 across the 39 apps
  with an estimate).
- The Google Play Top Free chart is left out of this snapshot: that day's capture is not the US chart.

The 2026-07-26 snapshot has no Google Trends reading for 20 apps. Their `search_tier` and
`divergence` are `unknown`.

## Columns

- **app** — display name.
- **trends_term** — the exact query measured on Google Trends (hand-picked to disambiguate
  brand names, e.g. "Claude AI", "Google Gemini").
- **search_tier** — coarse Google search-demand tier: Dominant > High > Moderate > Low >
  Minimal. Coarse on purpose (see caveats).
- **trends_interest_chatgpt100** — trailing-12-month mean Google Trends interest,
  anchor-normalized so ChatGPT = 100. Directional, **not** precise for the small tail.
- **best_app_store_rank** — best US overall chart position on the snapshot date across
  iOS/Play, Top Free + Grossing (null = not in the top 100 of any usable chart, or no official
  US listing). **ios_rank** / **android_rank** — per-store best.
- **chart_score** — 101 - best_app_store_rank (higher = better standing; null if off-chart).
- **ratings_count** — combined iOS+Play ratings count (install proxy), where matched.
- **sw_monthly_visits** — SimilarWeb estimated monthly web visits (absolute; blank = below
  SimilarWeb's floor). **sw_global_rank** — SimilarWeb global site rank.
- **divergence** — `downloads_not_search` | `search_not_downloads` | `aligned` |
  `unknown` (no search reading).

## Files

| File | What |
|---|---|
| `data/search-vs-store-ai-apps-2026-07-01-v2.csv` | **Corrected.** Study snapshot 2026-07-01, one row per app |
| `data/search-vs-store-ai-apps-2026-07-01-v2.json` | **Corrected.** Same rows + metadata + the search x store tier matrix |
| `data/search-vs-store-ai-apps-2026-07-26-v2.csv` | **Corrected.** Snapshot 2026-07-26, one row per app |
| `data/search-vs-store-ai-apps-2026-07-26-v2.json` | **Corrected.** Same rows + metadata + tier matrix |
| `data/search-vs-store-ai-apps-2026-07-01.csv` / `.json` | Superseded: wrong ranks, kept for reference |
| `data/search-vs-store-ai-apps-2026-07-26.csv` / `.json` | Superseded: wrong ranks, kept for reference |

The `.json` files are a metadata wrapper (`method`, `columns`, `tier_matrix`, `data[]`), so
the CSVs are the flat, directly-loadable tables.

## Caveats worth reading before you cite this

- **`trends_interest_chatgpt100` is coarse.** Google Trends rescales 0-100 against the largest
  term in each request, and ChatGPT out-searches the field so far that the small tail is mostly
  noise. Use the tiers; treat any correlation over these values as directional only.
- **`sw_monthly_visits` / `sw_global_rank` are joined from the nearest available panel date**
  when the daily SimilarWeb panel had no row for the snapshot date (see `similarweb_as_of` in
  the JSON metadata), a few days off from the rest of the row.
- These are point-in-time snapshots, not a rank history.

## Mirrors

| Where | Link |
|---|---|
| Hugging Face | https://huggingface.co/datasets/crawlora-net/search-vs-store |
| Kaggle | https://www.kaggle.com/datasets/plantpark/search-vs-store |
| Zenodo (DOI) | https://doi.org/10.5281/zenodo.21987676 |

## Citation

> Crawlora (2026). *Search vs. Store: AI App Search Demand vs App Store Rank vs Web Traffic
> (US, 2026)*, version 2 (corrected 2026-12-04). CC BY 4.0. https://doi.org/10.5281/zenodo.21987676

Collected with [Crawlora](https://crawlora.net?utm_source=github&utm_medium=referral&utm_campaign=search-vs-store).

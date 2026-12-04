# Search vs. Store — AI app search demand vs App Store rank vs web traffic (US, 2026)

One row per major AI app joining **three independent popularity signals**. Two
cross-sectional US snapshots (**2026-07-01** and **2026-07-26**), 40 curated AI apps each.
Aggregate/derived only — no raw records, no PII. License: **CC BY 4.0**.

- Study + methodology: <https://crawlora.net/blog/search-vs-store-2026?utm_source=github&utm_medium=referral&utm_campaign=search-vs-store>
- Dataset page: <https://crawlora.net/datasets/search-vs-store?utm_source=github&utm_medium=referral&utm_campaign=search-vs-store>
- Living index (daily panel + lead/lag test): <https://crawlora.net/search-vs-store?utm_source=github&utm_medium=referral&utm_campaign=search-vs-store>

## Correction (2026-12-04): use only the files ending in `-v3`

The files published here before, both those **without a suffix** and those ending in **`-v2`**,
carry **wrong store ranks**, and so are wrong in everything derived from them (`chart_score`,
`divergence`, the tier matrix).

1. The files without a suffix matched apps to chart rows by title or developer name, so
   unrelated apps counted: "Google Gemini #1" was Google One, "Udio #11" a photo-recovery app,
   and Doubao and Gauth were CapCut. The 2026-07-26 file also counted per-category chart ranks
   as overall ranks, and a few ratings counts had been taken from other apps (for example
   Talkie, Midjourney and Microsoft Copilot).
2. The `-v2` files fixed the matching but still used Google Play ranks. Every Google Play chart
   captured from 2026-06-19 to 2026-09-13 was requested without a country, so it is not reliably
   the US chart.

The `-v3` files match apps by store ID and use **US iPhone App Store charts only**. The older
files are kept unchanged for reference; do not use or cite their ranks.

**Withdrawn findings:** that App Store rank was the outlier next to search demand and web
traffic (first release), and that 9 apps charted and search demand and store rank broadly
agreed, correlation 0.63 (`-v2`).

## What the corrected 2026-07-01 snapshot shows

- 7 of the 40 apps were in the US iPhone top 100; 33 were not.
- Seven apps are **too few to say** whether Google search demand and store rank agree. Their
  rank correlation is 0.43, and 0.09 without ChatGPT.
- No app ranked far above its search tier. Character.AI, Grammarly and DeepSeek were searched
  but were not on the iPhone charts.
- SimilarWeb web visits tracked search demand closely (rank correlation 0.79 across the 39 apps
  with an estimate).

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
- **best_app_store_rank** — best US overall chart position on the snapshot date, Top Free
  + Grossing (null = not in the top 100, or no official US listing). In the `-v3` files this is
  the iPhone App Store only. **ios_rank** / **android_rank** — per-store best; `android_rank`
  is blank in the `-v3` files.
- **chart_score** — 101 - best_app_store_rank (higher = better standing; null if off-chart).
- **ratings_count** — combined iOS+Play ratings count (install proxy), where matched.
- **sw_monthly_visits** — SimilarWeb estimated monthly web visits (absolute; blank = below
  SimilarWeb's floor). **sw_global_rank** — SimilarWeb global site rank.
- **divergence** — `downloads_not_search` | `search_not_downloads` | `aligned` |
  `unknown` (no search reading).

## Files

| File | What |
|---|---|
| `data/search-vs-store-ai-apps-2026-07-01-v3.csv` | **Current.** Study snapshot 2026-07-01, one row per app |
| `data/search-vs-store-ai-apps-2026-07-01-v3.json` | **Current.** Same rows + metadata + the search x store tier matrix |
| `data/search-vs-store-ai-apps-2026-07-26-v3.csv` | **Current.** Snapshot 2026-07-26, one row per app |
| `data/search-vs-store-ai-apps-2026-07-26-v3.json` | **Current.** Same rows + metadata + tier matrix |
| `data/*-v2.csv` / `.json` | Superseded: Google Play ranks not reliably US, kept for reference |
| `data/*` without a suffix | Superseded: wrong ranks, kept for reference |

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
> (US, 2026)*, version 3 (corrected 2026-12-04). CC BY 4.0. https://doi.org/10.5281/zenodo.21987676

Collected with [Crawlora](https://crawlora.net?utm_source=github&utm_medium=referral&utm_campaign=search-vs-store).

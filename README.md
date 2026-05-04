# Stock Result Screener

Small Python CLI to answer three practical questions using Moneycontrol's results data:

- which companies are scheduled to report on a given date
- which of those already appear to have a same-day earnings update published
- for declared results, generate per-stock Markdown files with key metrics, result text, and an image-model prompt

The script uses:

- Moneycontrol's results-calendar page for the daily calendar metadata and earnings-update feed
- Moneycontrol's paginated earnings API for the full list of companies scheduled on the selected day
- Moneycontrol's stock-specific news feed as the result-text source
- Screener.in's company quarterly-results table as the preferred structured-metrics source when the latest quarter is visible there
- Moneycontrol's quarterly-results overview page as the structured fallback if Screener.in has not yet updated the latest quarter

## Requirements

- Python 3.11+
- `curl` available on the machine

No third-party Python packages are required.

## Run

```bash
cd /Users/parthdubey/PersonalDev/StockResultScreener
python stock_results_today.py
```

Useful options:

```bash
python stock_results_today.py --output json
python stock_results_today.py --date 2026-04-30
python stock_results_today.py --write-files
python stock_results_today.py --date 2026-04-30 --write-files
python stock_results_today.py --date 2026-04-30 --write-files --base-dir /some/path
python stock_results_today.py --debug
```

If `--date` is omitted, the script uses today's date in `Asia/Kolkata`.

## Generated Files

When `--write-files` is enabled, the script creates:

- `results_YYYY-MM-DD/summary.md`
- one Markdown file per declared stock, for example `results_2026-04-30/bajaj_finserv.md`

Each stock file includes:

- basic result metadata
- key metrics in `current | previous quarter | YoY quarter | QoQ | YoY` format
- the full parsed metric table from Screener.in when the latest quarter is visible there, or from a compatible first-cut result article when available
- cleaned result text from the matched stock-specific article
- an image-generation prompt you can feed to an image model

## Data Hierarchy

The script prefers sources in this order:

1. a same-day stock-specific result article for the narrative text
2. Screener.in's quarterly-results table when the expected latest quarter is visible there
3. the Moneycontrol quarterly-results overview page for fallback metrics such as Revenue, Gross Profit, and Net Profit

Screener.in requests are spaced by 6 seconds.

This means some large-cap files may contain a clean overview-metric table instead of a full financial-statement-style table if Moneycontrol does not publish the detailed first-cut article for that stock/date.

## Output Meaning

- `Declared = yes` means the script found a same-day Moneycontrol update that matches the company and looks like an actual result.
- `Declared = no` means the company is on the scheduled results calendar, but no same-day matching update was found yet.

## Caveats

- The `declared` signal is based on Moneycontrol updates, not exchange filings.
- Detailed per-metric tables depend on Screener.in or Moneycontrol exposing a compatible latest-quarter table for that stock/date.
- The script depends on Moneycontrol keeping its current page and API structure.

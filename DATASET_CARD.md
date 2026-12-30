---
license: other
license_name: see chiori.xyz terms
license_link: https://chiori.xyz/terms/
language:
  - en
  - zh
  - ja
tags:
  - ai-search
  - geo
  - citations
  - deepseek
  - doubao
pretty_name: chiori.xyz public AI search citation datasets
---

# chiori.xyz public AI search citation datasets

## Summary

25 CSV files published on [chiori.xyz](https://chiori.xyz/): the crawl dataset of chiori's own crawls of AI answers from 11 Dec 2026 to 29 Dec 2026, and 22 earlier files published for individual findings, collected between 11 and 18 Dec 2026 (HKT). Every file is a byte-for-byte copy of the file served on chiori.xyz. The full file list is on [chiori.xyz/data/](https://chiori.xyz/data/).

## Datasets

- **Crawl dataset, 11 Dec 2026 to 29 Dec 2026.** 532 crawls, 1,772 searches and 7,355 listed sources, across DeepSeek, Doubao, Yuanbao and Perplexity. Includes the full prompt and the full saved answer. [Files page](https://chiori.xyz/data/).
- **DeepSeek and Doubao pilot, 11 Dec 2026.** 168 runs, 598 search queries and 2,490 listed sources. [Files page](https://chiori.xyz/data/deepseek-doubao-pilot/).
- **Listed vs marked sources, 11 Dec 2026.** 2,490 listed sources, 168 runs and 615 DeepSeek marker numbers. [Finding](https://chiori.xyz/citations/listed-vs-marked/).
- **Country-suffix counts, 11 Dec 2026.** 5 summary tables (63, 28, 6, 28 and 728 rows). [Finding](https://chiori.xyz/citations/country-suffix/), [files page](https://chiori.xyz/data/country-suffix/).
- **Cited-page stability repeats, 14 Dec 2026.** 168 runs, 602 search queries and 2,609 listed sources. [Finding](https://chiori.xyz/citations/stability/), [files page](https://chiori.xyz/data/cited-page-stability-2026-12-14/).
- **DeepSeek site: queries, 11 and 14 Dec 2026.** 162 run and domain rows and 27 question and domain pairs. [Finding](https://chiori.xyz/fan-out/site-operator/).
- **Yuanbao and Perplexity login comparison, 15 Dec 2026 (unfinished, 7 of 56 planned runs).** 7 attempts, 1 search query and 22 listed sources. [Files page](https://chiori.xyz/data/yuanbao-perplexity-login-comparison/).
- **Doubao video cards, 18 Dec 2026 (25 of 28 Doubao answers saved).** 28 questions, 90 search queries and 461 listed sources. [Finding](https://chiori.xyz/citations/doubao-video-cards/), [files page](https://chiori.xyz/data/doubao-video-cards-2026-12-18/).

## What is not included

In the earlier files, question wording, answer transcripts, chat URLs and capture filenames are not published. Search queries identical to a benchmark prompt are replaced by the marker [withheld: identical to the benchmark prompt] (21 in the pilot, 26 in the 14 Dec 2026 repeats, 1 in the login comparison). Row-level citations for the five comparison engines in the country-suffix study are not published. SEOPulse benchmark summary files and the Hong Kong vs Singapore analysis tables are not copied here.

## Source and citation

Source: [chiori.xyz](https://chiori.xyz/). Methods: [chiori.xyz/methods/](https://chiori.xyz/methods/). Terms: [chiori.xyz/terms/](https://chiori.xyz/terms/). To cite a finding, use the citation line on its chiori.xyz page.

## Files

| File | Rows | Live copy |
|---|---|---|
| answers.csv | 532 | https://chiori.xyz/data/answers.csv |
| searches.csv | 1,772 | https://chiori.xyz/data/searches.csv |
| citations.csv | 7,355 | https://chiori.xyz/data/citations.csv |
| cited-page-stability-2026-12-14-citations.csv | 2,609 | https://chiori.xyz/data/cited-page-stability-2026-12-14-citations.csv |
| cited-page-stability-2026-12-14-queries.csv | 602 | https://chiori.xyz/data/cited-page-stability-2026-12-14-queries.csv |
| cited-page-stability-2026-12-14-runs.csv | 168 | https://chiori.xyz/data/cited-page-stability-2026-12-14-runs.csv |
| country-suffix-by-industry-citation.csv | 28 | https://chiori.xyz/data/country-suffix-by-industry-citation.csv |
| country-suffix-by-repeat-citation.csv | 6 | https://chiori.xyz/data/country-suffix-by-repeat-citation.csv |
| country-suffix-per-question.csv | 28 | https://chiori.xyz/data/country-suffix-per-question.csv |
| country-suffix-suffix-mix.csv | 728 | https://chiori.xyz/data/country-suffix-suffix-mix.csv |
| country-suffix-suffix-shares.csv | 63 | https://chiori.xyz/data/country-suffix-suffix-shares.csv |
| deepseek-doubao-pilot-citations.csv | 2,490 | https://chiori.xyz/data/deepseek-doubao-pilot-citations.csv |
| deepseek-doubao-pilot-queries.csv | 598 | https://chiori.xyz/data/deepseek-doubao-pilot-queries.csv |
| deepseek-doubao-pilot-runs.csv | 168 | https://chiori.xyz/data/deepseek-doubao-pilot-runs.csv |
| deepseek-site-operator-prompt-domain-table.csv | 27 | https://chiori.xyz/data/deepseek-site-operator-prompt-domain-table.csv |
| deepseek-site-operator-run-domain-table.csv | 162 | https://chiori.xyz/data/deepseek-site-operator-run-domain-table.csv |
| doubao-video-cards-2026-12-18-citations.csv | 461 | https://chiori.xyz/data/doubao-video-cards-2026-12-18-citations.csv |
| doubao-video-cards-2026-12-18-queries.csv | 90 | https://chiori.xyz/data/doubao-video-cards-2026-12-18-queries.csv |
| doubao-video-cards-2026-12-18-runs.csv | 28 | https://chiori.xyz/data/doubao-video-cards-2026-12-18-runs.csv |
| listed-vs-marked-2026-12-11-deepseek-markers.csv | 615 | https://chiori.xyz/data/listed-vs-marked-2026-12-11-deepseek-markers.csv |
| listed-vs-marked-2026-12-11-runs.csv | 168 | https://chiori.xyz/data/listed-vs-marked-2026-12-11-runs.csv |
| listed-vs-marked-2026-12-11-sources.csv | 2,490 | https://chiori.xyz/data/listed-vs-marked-2026-12-11-sources.csv |
| yuanbao-perplexity-login-comparison-citations.csv | 22 | https://chiori.xyz/data/yuanbao-perplexity-login-comparison-citations.csv |
| yuanbao-perplexity-login-comparison-queries.csv | 1 | https://chiori.xyz/data/yuanbao-perplexity-login-comparison-queries.csv |
| yuanbao-perplexity-login-comparison-runs.csv | 7 | https://chiori.xyz/data/yuanbao-perplexity-login-comparison-runs.csv |

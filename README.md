# chiori.xyz public datasets

This repository mirrors the public data files on [chiori.xyz](https://chiori.xyz/). chiori.xyz publishes dated findings about how AI answer engines search the web, list sources and cite them. Each file below is a byte-for-byte copy of the file served at its live URL on chiori.xyz, and each section links to the page that documents it.

The main dataset is the [crawl dataset](#crawl-dataset): three files that hold chiori's own crawls of AI answers from 11 Dec 2026 to 29 Dec 2026. The earlier files published for individual findings are kept unchanged, except the three Doubao video cards files, which now match the completed live copies.

The full list of public files, with row counts and collection dates, is on [chiori.xyz/data/](https://chiori.xyz/data/). How each collection was made, and what the files leave out, is on [chiori.xyz/methods/](https://chiori.xyz/methods/).

The repository holds 25 CSV files: the 3 crawl dataset files and 22 earlier files.

In the crawl dataset, the full prompt and the full saved answer are published. In the earlier files, question wording is not published: questions are named by id, industry and intent only. Where a search query in an earlier file was identical to a benchmark prompt, the query text is replaced by the marker [withheld: identical to the benchmark prompt]. The earlier files do not include answer transcripts, chat URLs or capture filenames.

## Contents

| Dataset | Files | Data collected |
|---|---|---|
| [Crawl dataset](#crawl-dataset) | 3 | 11 Dec 2026 to 29 Dec 2026 |
| [DeepSeek and Doubao pilot](#deepseek-and-doubao-pilot) | 3 | 11 Dec 2026 |
| [Listed vs marked sources](#listed-vs-marked-sources) | 3 | 11 Dec 2026 |
| [Country-suffix counts](#country-suffix-counts) | 5 | 11 Dec 2026 |
| [Cited-page stability repeats](#cited-page-stability-repeats) | 3 | 14 Dec 2026 |
| [DeepSeek site: queries](#deepseek-site-queries) | 2 | 11 and 14 Dec 2026 |
| [Yuanbao and Perplexity login comparison (unfinished)](#yuanbao-and-perplexity-login-comparison-unfinished) | 3 | 15 Dec 2026 |
| [Doubao video cards](#doubao-video-cards) | 3 | 18 Dec 2026 |

## Crawl dataset

chiori's own crawls of AI answers. One crawl is one prompt sent to one AI channel on one crawl date. The three files join on crawl id. To use one experiment, filter the answers file by experiment and crawl date, then take the searches and citations with the same crawl ids.

Files page: [chiori.xyz/data/](https://chiori.xyz/data/).

| File | Rows | Columns | Contents |
|---|---|---|---|
| [answers.csv](data/answers.csv) ([live](https://chiori.xyz/data/answers.csv)) | 532 | 14 | One crawl: crawl id, crawl date, prompt id, full prompt text, AI channel, repeat, region, login state, whether the answer was saved, full saved answer text, whether it searched, search query count, citation count, experiment. |
| [searches.csv](data/searches.csv) ([live](https://chiori.xyz/data/searches.csv)) | 1,772 | 8 | One search that an AI channel ran during a crawl: crawl id, crawl date, prompt id, AI channel, repeat, query index, query text, query language. 1,084 DeepSeek searches, 687 Doubao searches and 1 Perplexity search. |
| [citations.csv](data/citations.csv) ([live](https://chiori.xyz/data/citations.csv)) | 7,355 | 10 | One source that an AI channel listed during a crawl: crawl id, crawl date, prompt id, AI channel, repeat, position, title, URL, domain, site name. 3,677 Doubao sources, 3,656 DeepSeek sources, 12 Yuanbao sources and 10 Perplexity sources. |

| Experiment | Crawl date | Crawls |
|---|---|---|
| DeepSeek and Doubao pilot | 11 Dec 2026 | 168 |
| Cited-page stability | 14 Dec 2026 | 168 |
| Yuanbao and Perplexity login comparison (unfinished) | 15 Dec 2026 | 7 |
| Doubao video cards | 18 Dec 2026 | 56 |
| Search wording and year in titles | 21 Dec 2026 | 49 |
| Citation position and repeats | 22 Dec 2026 | 35 |
| Citation change since 11 Dec | 24 Dec 2026 | 42 |
| DeepSeek URL markers | 29 Dec 2026 | 7 |

521 of the 532 crawls have saved answer text. Two of these are sign-up messages from 15 Dec 2026. Region is blank because chiori's crawl records do not store one. A blank field means the information was not captured or is unknown. A zero means the information was captured and there were no items. Some earlier files record extra flags, such as video cards and inline citation markers. Those flags are not columns in the crawl dataset.

When chiori releases a new experiment based on its own crawls, its rows are added to these three files on chiori.xyz.

Findings that use this dataset include [citations](https://chiori.xyz/citations/), [cited-page stability](https://chiori.xyz/citations/stability/) and [fan-out](https://chiori.xyz/fan-out/).

## DeepSeek and Doubao pilot

DeepSeek and Doubao were each asked the same 28 questions 3 times on 11 Dec 2026 (repeats 1 to 3), from a signed-in session. 168 runs in total.

Files page: [chiori.xyz/data/deepseek-doubao-pilot/](https://chiori.xyz/data/deepseek-doubao-pilot/). Results: [chiori.xyz/experiments/deepseek-doubao-pilot/](https://chiori.xyz/experiments/deepseek-doubao-pilot/).

| File | Rows | Columns | Contents |
|---|---|---|---|
| [deepseek-doubao-pilot-runs.csv](data/deepseek-doubao-pilot-runs.csv) ([live](https://chiori.xyz/data/deepseek-doubao-pilot-runs.csv)) | 168 | 16 | One engine answering one question once: engine, repeat, industry, intent, sent time (HKT), whether it searched, query count, citation count, social and text-fragment citation counts, Doubao header fields, text and video card counts. 84 DeepSeek runs and 84 Doubao runs. |
| [deepseek-doubao-pilot-queries.csv](data/deepseek-doubao-pilot-queries.csv) ([live](https://chiori.xyz/data/deepseek-doubao-pilot-queries.csv)) | 598 | 10 | One search the engine issued: query index, query text, query language, site-operator flag. 333 DeepSeek queries and 265 Doubao queries. 21 query texts are withheld. |
| [deepseek-doubao-pilot-citations.csv](data/deepseek-doubao-pilot-citations.csv) ([live](https://chiori.xyz/data/deepseek-doubao-pilot-citations.csv)) | 2,490 | 17 | One source the engine listed: position, title, site name, URL, domain, social flag and platform, video-card flag, text-fragment flag and fragment. 1,118 DeepSeek sources and 1,372 Doubao sources. |

## Listed vs marked sources

The rows behind [Do DeepSeek and Doubao mark and name the sources they list?](https://chiori.xyz/citations/listed-vs-marked/), using the 11 Dec 2026 pilot answers. These files join to the pilot citations file on run id and position.

| File | Rows | Columns | Contents |
|---|---|---|---|
| [listed-vs-marked-2026-12-11-sources.csv](data/listed-vs-marked-2026-12-11-sources.csv) ([live](https://chiori.xyz/data/listed-vs-marked-2026-12-11-sources.csv)) | 2,490 | 23 | One listed source: position, domain, site name, video-card and Douyin flags, DeepSeek marker index, whether it was marked inline, Doubao inline labels, whether it was named in the answer, ghost citation flag, and name-matching fields. 17 Doubao rows from one run with no saved answer text are marked unknown. |
| [listed-vs-marked-2026-12-11-runs.csv](data/listed-vs-marked-2026-12-11-runs.csv) ([live](https://chiori.xyz/data/listed-vs-marked-2026-12-11-runs.csv)) | 168 | 13 | One run: whether the engine searched, sources listed, listed video cards, sources marked inline, sources named in the answer, marker occurrences, and whether the answer text is available. |
| [listed-vs-marked-2026-12-11-deepseek-markers.csv](data/listed-vs-marked-2026-12-11-deepseek-markers.csv) ([live](https://chiori.xyz/data/listed-vs-marked-2026-12-11-deepseek-markers.csv)) | 615 | 5 | One different DeepSeek marker number in each answer, across 84 DeepSeek runs: how many times it appears, and whether it matches a listed source's marker index or its list position. |

## Country-suffix counts

The counts behind [Do DeepSeek and Doubao cite more .cn and other country-suffix domains than five other AI engines?](https://chiori.xyz/citations/country-suffix/). Data collected 11 Dec 2026. The five other engines are ChatGPT, Gemini, Google AI Mode, Google AI Overview and Perplexity. Their row-level citations are not published; these files hold counts only.

Files page: [chiori.xyz/data/country-suffix/](https://chiori.xyz/data/country-suffix/).

| File | Rows | Columns | Contents |
|---|---|---|---|
| [country-suffix-suffix-shares.csv](data/country-suffix-suffix-shares.csv) ([live](https://chiori.xyz/data/country-suffix-suffix-shares.csv)) | 63 | 16 | Counts and shares of .cn, .hk or .sg, other country suffixes and any country suffix, per counting unit and engine group, including Hong Kong and Singapore groups. |
| [country-suffix-by-industry-citation.csv](data/country-suffix-by-industry-citation.csv) ([live](https://chiori.xyz/data/country-suffix-by-industry-citation.csv)) | 28 | 8 | Listed sources, .cn sources, any country-suffix sources and .hk or .sg sources, by industry and engine group (7 industries, 4 groups). |
| [country-suffix-by-repeat-citation.csv](data/country-suffix-by-repeat-citation.csv) ([live](https://chiori.xyz/data/country-suffix-by-repeat-citation.csv)) | 6 | 7 | DeepSeek and Doubao listed sources, .cn sources and any country-suffix sources, for repeats 1, 2 and 3. |
| [country-suffix-per-question.csv](data/country-suffix-per-question.csv) ([live](https://chiori.xyz/data/country-suffix-per-question.csv)) | 28 | 12 | One question: domains counted once per question, with .cn and any country-suffix counts, for DeepSeek, Doubao and the five other engines together. |
| [country-suffix-suffix-mix.csv](data/country-suffix-suffix-mix.csv) ([live](https://chiori.xyz/data/country-suffix-suffix-mix.csv)) | 728 | 6 | One public suffix for one engine group, counted as listed sources or as domains once per question, with a country-suffix flag. |

## Cited-page stability repeats

Repeats 4 to 6 of the same 28 questions, asked of DeepSeek and Doubao on 14 Dec 2026. These are the answers behind the 14 Dec 2026 figures on [cited-page stability](https://chiori.xyz/citations/stability/).

Files page: [chiori.xyz/data/cited-page-stability-2026-12-14/](https://chiori.xyz/data/cited-page-stability-2026-12-14/).

| File | Rows | Columns | Contents |
|---|---|---|---|
| [cited-page-stability-2026-12-14-runs.csv](data/cited-page-stability-2026-12-14-runs.csv) ([live](https://chiori.xyz/data/cited-page-stability-2026-12-14-runs.csv)) | 168 | 16 | One engine answering one question once, same columns as the pilot runs file. 84 DeepSeek runs and 84 Doubao runs. |
| [cited-page-stability-2026-12-14-queries.csv](data/cited-page-stability-2026-12-14-queries.csv) ([live](https://chiori.xyz/data/cited-page-stability-2026-12-14-queries.csv)) | 602 | 10 | One search the engine issued. 321 DeepSeek queries and 281 Doubao queries. 26 query texts are withheld. |
| [cited-page-stability-2026-12-14-citations.csv](data/cited-page-stability-2026-12-14-citations.csv) ([live](https://chiori.xyz/data/cited-page-stability-2026-12-14-citations.csv)) | 2,609 | 17 | One source the engine listed. 1,121 DeepSeek sources and 1,488 Doubao sources. |

## DeepSeek site: queries

The tables behind [Does a DeepSeek site: query predict the domain that gets cited?](https://chiori.xyz/fan-out/site-operator/). DeepSeek answered the same 28 questions 6 times: repeats 1 to 3 on 11 Dec 2026 and repeats 4 to 6 on 14 Dec 2026. The tables are built from the public query and citation files.

| File | Rows | Columns | Contents |
|---|---|---|---|
| [deepseek-site-operator-run-domain-table.csv](data/deepseek-site-operator-run-domain-table.csv) ([live](https://chiori.xyz/data/deepseek-site-operator-run-domain-table.csv)) | 162 | 12 | One DeepSeek run and one domain named in a site: query for that question on that day: date, question id, repeat, domain, whether the run used a site: query for it, listed source count, and whether the domain was cited (by host and by registrable domain). 81 rows per date. |
| [deepseek-site-operator-prompt-domain-table.csv](data/deepseek-site-operator-prompt-domain-table.csv) ([live](https://chiori.xyz/data/deepseek-site-operator-prompt-domain-table.csv)) | 27 | 12 | One question and domain pair, across 16 questions, with run counts and cited counts for runs with and without a site: query for that domain, on each date. |

## Yuanbao and Perplexity login comparison (unfinished)

Unfinished. 7 of 56 planned runs were recorded on 15 Dec 2026. Do not treat this as a finished result.

Files page: [chiori.xyz/data/yuanbao-perplexity-login-comparison/](https://chiori.xyz/data/yuanbao-perplexity-login-comparison/).

| File | Rows | Columns | Contents |
|---|---|---|---|
| [yuanbao-perplexity-login-comparison-runs.csv](data/yuanbao-perplexity-login-comparison-runs.csv) ([live](https://chiori.xyz/data/yuanbao-perplexity-login-comparison-runs.csv)) | 7 | 19 | One attempt: engine, login state, repeat, industry, intent, sent time (HKT), status, answer kind, whether it searched, query and citation counts, sign-up message, search-step labels and notes. |
| [yuanbao-perplexity-login-comparison-queries.csv](data/yuanbao-perplexity-login-comparison-queries.csv) ([live](https://chiori.xyz/data/yuanbao-perplexity-login-comparison-queries.csv)) | 1 | 11 | The one search Perplexity issued while logged in. Its query text is withheld. |
| [yuanbao-perplexity-login-comparison-citations.csv](data/yuanbao-perplexity-login-comparison-citations.csv) ([live](https://chiori.xyz/data/yuanbao-perplexity-login-comparison-citations.csv)) | 22 | 17 | One source the engine listed: 10 from Perplexity and 12 from Yuanbao, both logged in. |

## Doubao video cards

On 18 Dec 2026 Doubao was asked the same 28 questions once each, while signed in. 25 of the 28 answers are saved. P02, P19 and P20 ran, but their bodies were not saved. These earlier row-level files cover Doubao only. The crawl dataset includes both the Doubao and DeepSeek crawls from 18 Dec 2026.

Files page: [chiori.xyz/data/doubao-video-cards-2026-12-18/](https://chiori.xyz/data/doubao-video-cards-2026-12-18/). Results: [Are Doubao's video cards Douyin, and do other AI engines cite the same video platforms?](https://chiori.xyz/citations/doubao-video-cards/)

| File | Rows | Columns | Contents |
|---|---|---|---|
| [doubao-video-cards-2026-12-18-runs.csv](data/doubao-video-cards-2026-12-18-runs.csv) ([live](https://chiori.xyz/data/doubao-video-cards-2026-12-18-runs.csv)) | 28 | 11 | One question: whether the Doubao response was saved (25 saved, 3 not saved), whether Doubao searched, query count, listed source count and video card count. |
| [doubao-video-cards-2026-12-18-queries.csv](data/doubao-video-cards-2026-12-18-queries.csv) ([live](https://chiori.xyz/data/doubao-video-cards-2026-12-18-queries.csv)) | 90 | 10 | One search Doubao ran: query index, query text, query language and site-operator flag. No query text is withheld. |
| [doubao-video-cards-2026-12-18-citations.csv](data/doubao-video-cards-2026-12-18-citations.csv) ([live](https://chiori.xyz/data/doubao-video-cards-2026-12-18-citations.csv)) | 461 | 12 | One listed source: position, title, URL, domain, video-card flag and Douyin flag. 87 of the 461 listed sources are video cards. |

## Not in this repository

The SEOPulse benchmark answers are separate from chiori's crawl dataset. The benchmark summary files and the Hong Kong vs Singapore analysis tables stay on chiori.xyz and are not copied here. See [chiori.xyz/data/citation-summaries/](https://chiori.xyz/data/citation-summaries/) and [chiori.xyz/data/hk-vs-sg-2026-12-24/](https://chiori.xyz/data/hk-vs-sg-2026-12-24/).

## Stored values

The earlier files keep machine ids. For example, the question id is stored in the column named "prompt id", and intent values are stored as Buying_Intent, Definitional_Educational, Mid_Funnel_Comparison and Multi_Turn_Complex. In the crawl dataset, column names are lowercase and use underscores instead of spaces.

## Citing

To cite a finding, use the citation line on its chiori.xyz page, which gives the title, the stable URL and the date the data was collected. A figure belongs to the date printed with it. See [chiori.xyz/terms/](https://chiori.xyz/terms/).

# Design Doc: Tracking "Democrat" vs. "Democratic"

- **Author:** Dennis O'Brien
- **Status:** Draft
- **Last updated:** 2026-11-30

## Summary

This project measures how often writers use **"Democrat" as an adjective** ("the Democrat Party", "Democrat-led cities") where standard English calls for **"Democratic"**. It tracks that rate over time and breaks it out by speaker or outlet.

The core metric is a **misuse share**:

```
misuse share = Democrat-as-modifier / (Democrat-as-modifier + Democratic-as-party-modifier)
```

Using a share rather than raw counts keeps the metric stable as corpus size and news volume change.

Recommended approach, in order:

1. **Quick baselines with existing search tools** (no code): NOW corpus POS queries, Google Books Ngram, Media Cloud and GDELT phrase counts.
2. **A primary, high-quality series from the Congressional Record** (free full text since 1994, with speaker and party), classified with Python + spaCy.
3. **News at scale** via Media Cloud counts plus a parsed subset of Common Crawl News full text, broken out by outlet.
4. **Optional social layer**: Reddit (Arctic Shift) and Bluesky (Jetstream) for vernacular usage.

Every classifier is checked against a hand-labelled sample before any number is reported.

## Goals and non-goals

**Goals**

- A precise, documented rule for what counts as misuse, applied the same way to every corpus.
- A reproducible pipeline (notebooks + shared code) from raw text to classified hits to charts.
- Time series of the misuse share by party (Congress), outlet (news) and community (social).
- Published validation numbers (precision/recall) for each corpus.

**Non-goals**

- Judging either party. Findings are reported by speaker and outlet, and the rule, code and validation sample are published so others can check them.
- Republishing copyrighted news text. Only sentence-level hits, counts and metadata are stored.
- Real-time alerting. A periodic refresh is enough.

## The rule

**"Democrat" names a person. "Democratic" describes a thing.** If the word modifies something, use "Democratic".

Quick test: *if "Republican" would fit in that slot as a describing word, the D-form must be "Democratic".* "A Republican senator" → "a Democratic senator", never "a Democrat senator".

| Pattern | Example | Verdict |
| --- | --- | --- |
| Noun, singular or plural | "She is a Democrat." "Democrats won." | Correct |
| Possessive noun | "the Democrats' plan" | Correct |
| Appositive before a person's name | "said Democrat Nancy Pelosi" | Acceptable (noun in apposition); counted separately |
| Attributive before a common noun | "Democrat Party", "Democrat senators", "Democrat cities" | **Misuse** |
| Hyphenated compound modifier | "Democrat-led", "Democrat-controlled" | **Misuse** (standard: "Democratic-led") |
| Predicate adjective | "The district is very Democrat." | **Misuse** |
| "Democratic" modifying the party sense | "Democratic Party", "Democratic voters" | Correct (denominator) |

**Out of scope (false positives to exclude):**

- Proper names: *Arkansas Democrat-Gazette*, *Tallahassee Democrat*, *Democrat and Chronicle*.
- Other countries' parties, where the noun form is standard: UK *Liberal Democrat MP*, *Christian Democrat*, *Social Democrat*, *Sweden Democrats*.
- Lower-case "democratic" in its general sense ("democratic norms"), and sentence-initial "Democratic" that is not about the party.
- Historical names such as the *Democratic-Republican Party*.

**Quoted speech is tracked, not excluded.** A news story quoting a politician who says "Democrat Party" is a misuse by the speaker, not the outlet. Every hit gets a flag for authorial voice vs. inside quotation marks.

**Why it matters.** The form is not a neutral slip. Usage dictionaries describe dropping "-ic" as a [longstanding Republican habit](https://en.wikipedia.org/wiki/Democrat_Party_(epithet)), meant to separate the party from the positive sense of "democratic". George W. Bush used "Democrat majority" in his 2007 State of the Union, and Donald Trump has [said he uses it because it "sounds worse"](https://wlos.com/news/nation-world/whats-in-an-adjective-democrat-party-label-on-the-rise). That makes it a measurable partisan marker.

## Research questions

1. **Trend:** How has the misuse share changed since the mid-1990s, and is the rise steady or tied to events (campaigns, State of the Union addresses, 2016, 2020, 2024)?
2. **Who:** How does the share differ by speaker party in Congress, and by outlet partisanship in news?
3. **Diffusion:** Is the form spreading from quoted speech into the authorial voice of outlets, including mainstream ones?
4. **Collocates:** Which nouns does "Democrat" attach to most (Party, senators, -led, -run, cities, governors), and has that mix changed?
5. **Register:** Is misuse more common in vernacular text (Reddit, Bluesky) than in edited text (news, books)?

## Candidate corpora

The best primary corpus is the **Congressional Record**: free full text, decades of coverage, and every speech has a speaker whose party is known. News is the most interesting corpus but the hardest to get as full text.

| Corpus | What it is | Coverage | Full text? | Speaker / source metadata | Access and cost | Main limitation |
| --- | --- | --- | --- | --- | --- | --- |
| [Congressional Record (GovInfo)](https://govinfo.gov/features/api) | Floor speeches, House and Senate | Daily edition 1994–present; bound edition 1951–2001, 2005–2011 ([list](https://www.govinfo.gov/help/resource-list)) | Yes | Speaker; party via a join to a legislator roster such as [congress-legislators](https://github.com/unitedstates/congress-legislators) | Free API key | Speeches only; some formatting cleanup needed |
| [Media Cloud](https://mediacloud.org/media-cloud-search) | Open news archive with curated source collections | Story index since 2008; directory of 60,000+ sources | No (counts, URLs, metadata) | Outlet; country and topic collections | Free; [4,000 API requests a week](https://mediacloud.org/documentation/faqs) | Phrase search only, no server-side parsing |
| [GDELT DOC 2.0](https://blog.gdeltproject.org/gdelt-doc-2-0-api-debuts/) | Global news monitoring | Timelines from 2017; article lists limited to the [last 3 months](https://blog.gdeltproject.org/doc-2-0-updates-1-5-year-searching-and-updated-mobile-interface/) | No | Domain, country, language | Free, no key | Coarse; machine-translated sources mixed in |
| [NOW corpus](https://english-corpora.org) | News on the Web, POS-tagged | 23.4B+ words, 2010 to yesterday, 20 countries | Snippets in the web UI; full text sold separately | Source, country, date | Free tier with limits; paid full-text data | Web interface, not built for bulk pipelines |
| [Common Crawl News](https://blog.commoncrawl.org/blog/news-dataset-available) | Raw news-site crawl (WARC) | 2016–present | Yes | URL, crawl date | Free; preprocessed copies on Hugging Face ([~600M articles to mid-2024](https://huggingface.co/datasets/stanford-oval/ccnews)) | Large; crawl date is not publish date |
| [Google Books Ngram](https://books.google.com/ngrams/info) | Phrase frequencies in books, POS-tagged | Up to 2022 | No | None | Free | Books only; lags years behind |
| [Reddit via Arctic Shift](https://github.com/ArthurHeitmann/arctic_shift) | Posts and comments | 2005 to recent; dumps plus a search API | Yes | Subreddit, author | Free; one-person project | Subreddit is a rough proxy for politics |
| [Bluesky Jetstream](https://atproto.com/guides/streaming-data) | Live JSON stream of public posts | From the day collection starts | Yes | Author | Free, no key | Forward-only; user base skews left |
| [American Presidency Project](https://www.presidency.ucsb.edu) | Presidential speeches, statements, debates | Centuries | Yes | Speaker | Free web site, scraping needed | Small; check terms of use before scraping |

**Not recommended:** X/Twitter, because current API access is costly and restricted. Google Trends measures what people *search for*, not how they write: it is a side panel ("Democrat Party" vs "Democratic Party" search interest), not a usage corpus.

## Tools

The corpus decides the tool. Where there is full text, use **Python + spaCy** and classify every hit. Where there is only a search box, use **phrase-count ratios** and accept a cruder metric.

| Tool | Role in the project | Works with |
| --- | --- | --- |
| Python + spaCy (`en_core_web_trf`) | Dependency parse of each hit: is "Democrat" a `compound`/`amod` on a common noun (misuse), or a subject/object (noun)? | Congressional Record, CC-News, Reddit, Bluesky, presidential texts |
| spaCy `Matcher` + regex | Cheap prefilter (`\bDemocrat\b` not followed by "s" or "'s") and the exclusion list of proper names | Everything with full text |
| LLM classifier (optional) | Adjudicate the ambiguous 5–10% the parser is unsure about, using the rule table as a prompt; batch mode keeps it cheap | Same as spaCy |
| [`mediacloud` Python client](https://mediacloud.org/documentation/search-api-guide) | Phrase-count queries by source collection and date | Media Cloud |
| [`gdeltdoc`](https://pypi.org/project/gdeltdoc/) | Timeline-volume queries for exact phrases | GDELT |
| NOW web interface | POS queries such as `Democrat _nn*` vs `Democratic _nn*` with no code | NOW corpus |
| Ngram Viewer | Ratio queries like `(Democrat Party / (Democrat Party + Democratic Party))` | Google Books |
| Hugging Face `datasets` (streaming), `fastwarc`, `trafilatura` | Pull and clean news full text without downloading everything | CC-News |
| DuckDB + Parquet | Store hits, labels and metadata; aggregate by month, party, outlet | All |
| Plotly or Altair | Time series and small multiples | All |
| Google Trends | Search-interest side panel only; the official API is an [alpha open to approved testers](https://developers.google.com/search/apis/trends) | Google search |

**Two metrics, depending on the tool:**

- **Parsed share** (full-text corpora): every "Democrat" token is classified, so the numerator includes every attributive use, not just a fixed phrase list.
- **Phrase-ratio proxy** (count-only tools): for a fixed basket of bigrams, the share is `count("Democrat X") / (count("Democrat X") + count("Democratic X"))` for X in {Party, senator(s), lawmakers, leaders, governor, voters, -led, -controlled, -run, primary}. It misses rare nouns but is comparable across tools.

Running the phrase-ratio proxy on the Congressional Record as well gives a bridge: if the two metrics move together there, the proxy is trustworthy for news.

## Methodology

Each occurrence of "Democrat" or "Democratic" becomes one labelled row; every reported number is an aggregate of those rows, with a stated precision from a hand-checked sample.

### Pipeline

1. **Collect** documents with date, source and (where known) speaker and party. Store as Parquet.
2. **Prefilter** with regex to sentences containing `Democrat` or `Democratic` (capitalised). This cuts parsing volume by 99%+.
3. **Exclude** known false positives with a maintained list: newspaper names, foreign parties, *Democratic-Republican*.
4. **Parse** each sentence with spaCy. Classify each token by its dependency relation and head (see the diagram below).
5. **Flag quotes**: is the token inside quotation marks, and is the quote attributed to someone? Keep authorial and quoted hits as separate series.
6. **Adjudicate** low-confidence cases with an LLM or by hand.
7. **Aggregate** monthly (Congress, news) or weekly (social): misuse share = misuse ÷ (misuse + correct adjective). Report Wilson 95% intervals; suppress cells with fewer than ~30 modifier uses.

### Classifying each hit

Every token lands in exactly one bucket; only the last is misuse. Every bucket also carries a flag: authorial voice, or inside quotation marks.

```mermaid
flowchart TD
    T[Token: Democrat or Democratic] --> Q1{On the exclusion list?}
    Q1 -- yes --> X[Excluded<br/>newspaper names, foreign parties]
    Q1 -- no --> Q2{Spelled 'Democratic'?}
    Q2 -- yes --> A[Correct adjective - denominator<br/>party sense only; other senses excluded]
    Q2 -- no --> Q3{Plain noun?<br/>subject, object, possessive}
    Q3 -- yes --> N[Noun use: correct<br/>'a Democrat', 'the Democrats' plan']
    Q3 -- no --> Q4{Directly before a person's name?}
    Q4 -- yes --> P[Appositive: tracked separately<br/>'said Democrat Nancy Pelosi']
    Q4 -- no --> M[Misuse - numerator]
    style M stroke-width:3px
```

The misuse share is the bottom bucket divided by the bottom bucket plus the "correct adjective" bucket; appositives are reported on their own.

### Validation

- Hand-label a stratified random sample of about 500 hits per corpus (more for news), blind to the classifier's output.
- Report precision and recall for the misuse class; target precision of 95% or better before publishing a chart.
- Re-label 100 hits after any change to the rules, to catch drift.

### Segmentation and analysis

- *Congress:* share by party, chamber and individual member; a member-level table shows who drives the trend.
- *News:* share by outlet and by partisan collection, authorial voice only, to test diffusion into mainstream copy.
- *Social:* share by subreddit, as a rough political sort.
- *Events:* changepoint detection (e.g. `ruptures`) on the monthly series, then line up breaks with dated events.
- *Collocates:* top nouns following "Democrat" by year.

### Normalisation pitfalls

- Raw counts rise in election years simply because there is more political text. The share removes most of that.
- News sources enter and leave the archives over time. Compute shares on a fixed panel of outlets present in every year, alongside the full set.
- Common Crawl dates are crawl dates; use the article's published date when the extractor finds one.

## Plan

Start with free, no-code baselines to see the shape of the trend, then build one rigorous series (Congress) before spending effort on news at scale.

1. **Phase 0 — Baselines (an afternoon).** NOW POS queries, an Ngram ratio, Media Cloud and GDELT phrase ratios, and a Google Trends side panel. Output: rough charts and a list of surprises to explain.
2. **Phase 1 — Congressional Record (the core).** GovInfo API pull for 1994–present, party join, spaCy pipeline, 500-hit validation set. Output: misuse share by party, 1994–2026, plus a member leaderboard.
3. **Phase 2 — News.** Media Cloud phrase-ratio proxy by outlet and partisan collection; a parsed CC-News subset (for example, a fixed panel of 50 US outlets) for authorial-vs-quoted analysis. Output: outlet-level shares and a diffusion chart.
4. **Phase 3 — Social and monitoring (optional).** Arctic Shift subreddits for history; a small Jetstream collector for a live weekly series. Output: a refreshing dashboard.

**Deliverables:** this repo (notebooks, shared pipeline code, exclusion lists, labelled validation sets), a Parquet dataset of classified hits, and a write-up with three or four headline charts.

## Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Quoted speech inflates news numbers | Separate authorial and quoted series from day one |
| Parser mislabels headlines and all-caps text | Case-insensitive rules for headlines; validate headlines as their own stratum |
| News full text is copyrighted | Keep only sentence-level hits and counts; never commit or republish articles |
| Source panels change over time | Report a fixed-panel series next to the full one |
| Tool or API changes | Jetstream is [not promised as a stable API](https://atproto.com/blog/jetstream); Arctic Shift is a one-person project; the Trends API is alpha. Snapshot raw pulls locally |
| Political framing | Publish the rule, code and validation sample; report findings by speaker and outlet, not as a verdict on either party |

## Open questions

- Notebook and package layout (to be settled in the first working session).
- Which spaCy model to standardise on (`en_core_web_trf` accuracy vs `en_core_web_lg` speed).
- Where large raw data lives (local, cloud bucket) and what, if anything, is committed.
- Which fixed panel of news outlets to use for Phase 2.

## Sources

- [Democrat Party (epithet), Wikipedia](https://en.wikipedia.org/wiki/Democrat_Party_(epithet))
- [AP: What's in an adjective? 'Democrat Party' label on the rise](https://wlos.com/news/nation-world/whats-in-an-adjective-democrat-party-label-on-the-rise)
- [GovInfo API](https://govinfo.gov/features/api) and [resource list](https://www.govinfo.gov/help/resource-list)
- [Media Cloud Search](https://mediacloud.org/media-cloud-search), [FAQ](https://mediacloud.org/documentation/faqs), [Media Cloud 2.0 paper (ICWSM 2026)](https://ojs.aaai.org/index.php/ICWSM/article/view/42778)
- [GDELT DOC 2.0 API](https://blog.gdeltproject.org/gdelt-doc-2-0-api-debuts/)
- [English-Corpora.org (NOW)](https://english-corpora.org)
- [Common Crawl News](https://blog.commoncrawl.org/blog/news-dataset-available)
- [Google Ngram Viewer release notes](https://books.google.com/ngrams/info)
- [Arctic Shift](https://github.com/ArthurHeitmann/arctic_shift)
- [AT Protocol streaming data / Jetstream](https://atproto.com/guides/streaming-data)
- [Google Trends API alpha](https://developers.google.com/search/apis/trends)

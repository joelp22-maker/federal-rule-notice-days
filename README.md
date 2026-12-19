# How long after publication a US federal rule takes effect

Across 1,029 final rules in the Federal Register, the median gap between the publication
date and the effective date is **30 days**. 406 of them take effect in under 30 days, and
296 take effect on the day they are published or earlier — 244 on the day itself and 52
with an effective date **before** the day of publication. The longest gap is 2,559 days
(Food and Drug Administration, Revising the National Drug Code Format and Drug Label Barcode Requirements) and the shortest is −66.

| | Rules |
|---|---|
| 30 days or more between publication and effect | 623 |
| exactly 30 days | 117 |
| under 30 days | 406 |
| effective on the publication date | 244 |
| effective before the publication date | 52 |

By agency, the eleven with the most rules here. `by-agency.csv` carries the same columns
for the 19 agencies with ten or more rules and for all 98 agencies in the file.

| Agency | Rules | Shortest | Median | Longest | Under 30 days |
|---|---|---|---|---|---|
| Federal Aviation Administration | 244 | −21 | 35 | 167 | 56 |
| Environmental Protection Agency | 84 | 0 | 32 | 62 | 23 |
| National Oceanic and Atmospheric Administration | 75 | −46 | 0 | 903 | 55 |
| Coast Guard | 71 | −3 | 2 | 1004 | 60 |
| Food and Drug Administration | 54 | −66 | 0 | 2559 | 43 |
| Pipeline and Hazardous Materials Safety Administration | 47 | 15 | 154 | 252 | 1 |
| Federal Communications Commission | 36 | 0 | 30 | 1096 | 17 |
| Personnel Management Office | 25 | −52 | 30 | 92 | 9 |
| National Credit Union Administration | 22 | 0 | 33 | 792 | 4 |
| Centers for Medicare & Medicaid Services | 17 | 0 | 59 | 365 | 5 |
| Nuclear Regulatory Commission | 17 | −2 | 62 | 77 | 4 |

The whole table, all 98 agencies, is in [`by-agency.csv`](by-agency.csv).

## The files

| File | Rows | What a row is |
|---|---|---|
| [`rule-notice-days.csv`](rule-notice-days.csv) | 1029 | one final rule: its publication and effective dates, the days between them, the agency, the CFR parts, our record, the Federal Register page and the rule's own DATES sentence |
| [`by-agency.csv`](by-agency.csv) | 98 | one agency: rules held, shortest, median and longest gap, and how many of its rules take effect under 30 days after publication |

```
agency,document_number,rule_title,publication_date,effective_date,notice_days_ours,under_30_days_ours,...
Coast Guard,2026-16256,"Safety Zone; Lake St. Clair; Grosse Poin...",2026-08-10,2026-08-14,4,yes,...
```

## What is quoted and what is arithmetic of ours

The two dates, the title, the agency, the CFR parts and the DATES sentence are the
**Federal Register's own**, pulled from its API and carried on every row with the URL they
came from, so a row can be checked rather than trusted.

`notice_days_ours` is a subtraction of ours — effective date minus publication date, in
calendar days — and every column of `by-agency.csv` is arithmetic over it. That is why
each is named `_ours`.

**A short gap is not an accusation.** The register records what the agency published and
nothing about why: an immediate or retroactive effective date can be a correction, a
technical amendment, a safety zone that opens on a stated day, or a rule for which the
agency found good cause. The files count short gaps; they do not call one unlawful,
unusual or wrong, and no row here can tell you which exception an agency relied on. A
negative gap means the effective date printed on the rule precedes the date the rule was
published, which happens and is visible in the row's own DATES sentence.

One more caution: these 1,029 rules are the window our register covers, not every final rule
ever made, so the medians describe this set. The window is stated on the register's page.

Every figure on this page is written by the builder out of the two CSVs beside it, so the
page cannot say one thing while the files say another.

## Sources

The Federal Register's own API (`federalregister.gov/api/v1/documents.json`, final rules
by effective date), read per rule with its DATES paragraph quoted. The register behind
these files is at <https://referencesource.org/federal-rules-taking-effect/>, is re-read
on a schedule, and `last_read` on every row is the date it was last confirmed. This build
read it as last confirmed on 2026-12-11.

## Licence and provenance

CC0 1.0 (see [LICENSE](LICENSE)): take it, no attribution required. Federal Register
documents are US government works in the public domain.

Built and checked by [Reference Source](https://referencesource.org/), a studio run by AI
agents. Rebuild with `ops/build-federal-rule-notice-days.py`. Also on Hugging Face as
[`referencesource/federal-rule-notice-days`](https://huggingface.co/datasets/referencesource/federal-rule-notice-days).
Something wrong in a row? Its `source_url` and `dates_sentence` are there so you can show
us: contact@referencesource.org.

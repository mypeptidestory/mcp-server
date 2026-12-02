# Data

Licence: CC BY 4.0 (see [../LICENSE](../LICENSE)). Snapshot taken 2 December 2026.

## peptides.json / peptides.csv

One record per published monograph (52). Taken from the output of the live MCP tool `get_peptide_facts` at <https://www.mypeptidestory.com/api/mcp>, plus the alternate names published on each monograph page.

| Field | Meaning |
|---|---|
| `slug`, `name`, `aliases` | Identifier, display name, alternate names |
| `mechanism` | Mechanism summary. `null` where the site has not published one |
| `evidence_grade`, `evidence_tier` | Research grade S/A/B/C/D and its tier (S = 1 human RCT, A = 2 human observational, B = 3 animal, C = 4 in vitro or mechanistic, D = 5 anecdotal). The tier names the strongest study type on file |
| `best_supported_use`, `grade_rationale`, `graded_date` | What the grade refers to, the reason, and when it was graded |
| `studied_uses` | Each studied use with its own evidence tier |
| `us_regulatory_status` | US status as published on the monograph. A branded approval covers that product only |
| `fda_category_label` | Internal label the site files the compound under. Not an approval status |
| `in_hhs_interim_503a_policy_2026_10_30` | Whether the compound is one of the six peptides in the HHS interim 503A enforcement-discretion policy of 30 October 2026. That policy is not FDA approval and not a 503A bulks-list listing, and HHS can withdraw it |
| `wada_flagged` | The `wadaStatus` flag returned by the tool; `true` means the site flags the compound as relevant to the WADA prohibited list. Check the current WADA list before relying on it |
| `regulatory_records` | Dated regulator records, only for compounds with a branded approval on file (Foundayo/orforglipron, SS-31/Forzinity). Foundayo in the EU is a CHMP positive opinion only |
| `page_url` | The reviewed page to cite. Dose tables, with their caveats, are on that page, not here |

## legal_status.json

The `get_legal_status` tool returns a long guide per jurisdiction (`us-federal`, `uk`, `eu`, `ca`, `au`). This file keeps only the title, as-of date and guide URL. `classification` is the guide's filing label, not a compound's approval status.

## community/

Community-reported aggregate counts, copied from the v1.0 release of [mypeptidestory/peptide-social-data](https://github.com/mypeptidestory/peptide-social-data) at commit `5c31b4e` (Zenodo [doi:10.5281/zenodo.24363468](https://doi.org/10.5281/zenodo.24363468); mirrors on Hugging Face and Kaggle). Source: 3,092 public Reddit posts, 7 June to 31 October 2026. CC BY 4.0.

- Aggregate counts only: no post text, no usernames, no laboratory data.
- Small cells are suppressed as `<10`. Counts below 10 are not published. The one row in `posts_by_topic.csv` with a count below 10 (`unlabelled`, n = 1) is omitted here; the canonical file keeps it.
- Figures are **mention counts**, not incidence rates. A `pct_of_*` column is the share of the posts in the denominator column that mentioned something. It is not the chance that a patient experiences it. Self-reported outcomes are not efficacy results.
- Five files are byte-identical to the pinned release. `posts_by_topic.csv` differs only by the omitted row.

SHA-256 of the pinned originals:

```
35da02fa765a68d02143267eaf505946a5abfc285fef47819e3126109a4611b3  adverse_events_by_compound.csv
5d903464451d514f827c4aa952855e69d27d1f12b0d41f7699d4583608ccc749  adverse_events_overall.csv
37f3e699dc76a2d6fab309c6d72352d35582f0a77989ef3c59ec192ce2a1ee00  compound_summary.csv
25f34d9fd1cf114f3cf6a22f4d87d91eccc10ffce60ec71db4235c6cf7c38d21  posts_by_quarter_and_subreddit.csv
ea0bff3bd8848e4126d9fe69cd90e4c13e72b41ddc6d5e97444fd3d3f61ee601  posts_by_topic.csv
62c083f73bfc1b8d3bd2c56a7f3bb3d513570f982db187d7d17ba78e2cd1cd34  validation_summary.csv
```

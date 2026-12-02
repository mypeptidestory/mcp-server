# MyPeptideStory MCP server

A free, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for evidence-graded information on peptide therapeutics. An AI agent can look up peptide facts, legal status, licensed clinics and providers, and open datasets, and gets the page URL to cite with every answer.

This repository holds the public description of the server, its registry manifest, and a small open snapshot of the core data behind it. The server itself is hosted by MyPeptideStory; its source is not in this repository.

> **Not medical advice.** See [DISCLAIMER.md](DISCLAIMER.md). No dose figures are published here or returned by the server.

## Endpoint

```
https://www.mypeptidestory.com/api/mcp
```

- Transport: Streamable HTTP
- Authentication: none (free public tier, 60 requests per minute; commercial keys with higher limits are available)
- Read-only
- Manifest: <https://www.mypeptidestory.com/.well-known/mcp.json>
- Server card: <https://www.mypeptidestory.com/api/mcp/server-card>

Official MCP Registry name: **`com.mypeptidestory/reference`**
([registry entry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.mypeptidestory))

## Client configuration

```json
{
  "mcpServers": {
    "mypeptidestory": {
      "type": "http",
      "url": "https://www.mypeptidestory.com/api/mcp"
    }
  }
}
```

Or call a tool directly:

```bash
curl -s https://www.mypeptidestory.com/api/mcp \
  -H "content-type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"get_peptide_facts","arguments":{"peptide":"BPC-157"}}}'
```

## Tools

| Tool | What it does |
|---|---|
| `search_content` | Search published articles, cornerstones and comparisons. Returns titles, summaries and URLs. |
| `get_peptide_facts` | Evidence-graded facts for one peptide: what it is, mechanism, evidence grade, US regulatory category, WADA flag, and each studied use with its evidence tier. Dose figures are not returned. |
| `get_legal_status` | Published legal and regulatory guide for a jurisdiction: `us-federal`, `uk`, `eu`, `ca` or `au`. |
| `get_clinics` | Licensed telehealth and medical clinics from the verified directory, optionally by US state. |
| `match_clinics` | Match someone to licensed telehealth clinics on non-clinical criteria (US by state, UK and parts of the EU by country). |
| `list_calculators` | List the site's interactive tools and calculators. |
| `list_providers` | Licensed US telehealth providers that prescribe compounded peptides, with listed prices and terms. Prescription only; a listing is not a recommendation. |
| `list_datasets` | The open aggregate datasets (CC BY 4.0), each with its CSV URL and caveats. |
| `list_diagnostic_labs` | Vetted direct-to-consumer diagnostic blood-test labs (US and UK). Informational only. |

## How to read the data

- Every clinical claim carries an **evidence tier**: Tier 1 human randomised trial, Tier 2 human observational, Tier 3 animal, Tier 4 in vitro or mechanistic, Tier 5 anecdotal. Research grades map S = Tier 1, A = Tier 2, B = Tier 3, C = Tier 4, D = Tier 5. Keep the tier with the claim.
- Community figures are **mention counts**, not incidence rates. People who experience nothing rarely post.
- Self-reported outcomes are not efficacy results.
- A branded approval covers that product, that form and that country. It does not cover a compounded or research-chemical version.
- Foundayo (orforglipron) is FDA-approved in the US and MHRA-authorised in the UK. In the EU it has a CHMP positive opinion only, not a European Commission marketing authorisation.

## What is in this repository

| Path | Contents |
|---|---|
| [`server.json`](server.json) | Manifest published to the official MCP Registry |
| [`data/peptides.json`](data/peptides.json), [`data/peptides.csv`](data/peptides.csv) | Core facts for 52 monographs: name, aliases, mechanism where published, evidence grade and tier, studied uses, US regulatory status, WADA flag |
| [`data/legal_status.json`](data/legal_status.json) | Pointers to the five jurisdiction guides, with as-of dates |
| [`data/community/`](data/community) | Community-reported aggregate counts from the published Reddit dataset, v1.0 |
| [`DISCLAIMER.md`](DISCLAIMER.md) | Medical and legal disclaimer |
| [`LICENSE`](LICENSE) | MIT for code and configuration, CC BY 4.0 for data |

See [`data/README.md`](data/README.md) for field definitions, provenance and limits.

## Links

- Developer page: <https://www.mypeptidestory.com/developers>
- Research: <https://www.mypeptidestory.com/research>
- Open datasets index: <https://www.mypeptidestory.com/data>
- LLM map: <https://www.mypeptidestory.com/llms.txt>
- Dataset on Zenodo: [doi:10.5281/zenodo.24363468](https://doi.org/10.5281/zenodo.24363468)
- Dataset on GitHub (canonical files): <https://github.com/mypeptidestory/peptide-social-data>
- Dataset mirror on Hugging Face: <https://huggingface.co/datasets/MyPeptideStory/glp1-peptide-reddit-self-reports-2026>
- Dataset mirror on Kaggle: <https://www.kaggle.com/datasets/mikkmaal/glp1-peptide-reddit-self-reports-2026>

## Attribution

Data: CC BY 4.0. Cite as "MyPeptideStory (mypeptidestory.com)" and link to the page you used. Every clinical page is reviewed by Marko Maal, MSc Pharmacy.

Published by MyPeptideStory (Premium Administration OÜ, Tallinn, Estonia).

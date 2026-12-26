# Global health AI gap map: methods

How the map was built, what each field means, and what it can't tell you. Values are a snapshot as of 26 December 2026.

The map lists 510 AI and digital tools for primary care and community health work, with a focus on low- and middle-income settings. The tool list itself is the `gap-map-v0_1` Google Sheet; its README tab defines every column.

## Scope

The map covers AI and digital tools that support primary care and community health work in low- and middle-income settings. We count the enabling layer too: models, runtimes, benchmarks and data governance tools that other products are built on. Tools built for high-income settings stay in the map and are tagged for low-resource fit, so readers can see what exists and what hasn't travelled.

## Sources

| Source | When | What it added |
|---|---|---|
| Current AI product database, searched by Carl Cervone | October 2026 | 177 tools, each rated 0 to 5 on openness, adoption, capability and evidence |
| Research sweep 1 (AI agents) | 8 October 2026 | 100 candidate tools with primary sources, merged into the list in November |
| Research sweep 2 (AI agents) | 5 November 2026 | 179 tools not in Carl's list, including the merged October candidates |
| Literature and model search (code in this folder) | November 2026 | Leads from published studies and model libraries. Leads only, not yet in the map |
| Approvals database (AI agents) | December 2026 | 136 regulator-approved AI devices (FDA, CE or China's NMPA) from the chinadtx.org database that do one of our functions, in any country; 134 after merging duplicates |

Every tool carries a provenance tag: `carl` for Carl's list only (148, after splitting rows that combined several products), `agentic_sweep` for our search only (177), `both` for tools in Carl's list that our research also surfaced, in the October sweep or the literature search (51), and `regulatory_db` for regulator-approved devices from the approvals database (134).

## How we searched

1. **Carl's search.** Current AI's product database (more than 60,000 AI products), searched against the Lancet primary care use cases.
2. **Sweep 1, 8 October.** Six searches in parallel: mental health, Sub-Saharan Africa, Asia and Latin America, AI-native products launched since 2024, open models, and filling the deployability fields for the tools we already had.
3. **Sweep 2, 5 November.** Nine agents worked in parallel. Two searched the functions that looked empty, two checked the October candidates against the list for duplicates, and five went through the existing tools one function group at a time. For the functions that looked empty, agents kept searching until new searches stopped finding new tools. For the rest, the search budget ran out first. All 222 searches were logged.
4. **Literature and model search.** `sweep.py` in this folder queries Europe PMC (published studies and preprints since 2019) for the thinnest functions, and Hugging Face for speech, text-to-speech and translation models in 24 priority languages plus the most-used medical text models. It checks every result against the existing list. It does not search GitHub.

5. **Approvals database, December 2026.** AI agents went through a database of 1,712 regulatory approvals of AI medical devices from the FDA, CE and China's NMPA. Most are hospital imaging tools outside our functions. The agents reviewed the 427 products in primary-care areas, kept those that do one of our jobs in any country, checked each against its own sources, and dropped those that turned out not to use AI, to be hospital- or lab-only, or that couldn't be identified. Each added device is tagged for how well it fits low-resource settings.

Three rules shaped the sweeps. We found all the tools first and filled the most important fields for each, rather than filling every field for a few. We judged deployability against written conditions, not against a particular audience. And we recorded searches that found nothing as carefully as searches that found something.

## How tools are sorted

Each tool sits under the one function it mainly does. Functions come from the Lancet Primary Care taxonomy (Allen et al., 2025, Table 1), plus 11 we added where the taxonomy didn't fit community health work or low-resource settings.

| Group | Functions | From the Lancet taxonomy | Added by us | Example we added |
|---|---|---|---|---|
| Patients and the public | 7 | 6 | 1 | Local-language voice interface for clients |
| Health workers | 16 | 12 | 4 | Voice-to-form in local languages |
| Health system managers | 6 | 4 | 2 | Supervisor copilot and supervision analytics |
| Data services | 4 | 4 | 0 | - |
| Enabling layer | 4 | 0 | 4 | Runtime and edge inference |
| **Total** | **37** | **26** | **11** | |

The Lancet count includes two functions the paper named without a code (interpreting captured data, and equity monitoring); we gave them codes. Health financing uses the WHO code. Enabling-layer tools reach users through other products, so each one also lists the functions it supports.

## What we record for each tool

**Core fields, filled for every tool our search added:**

| Field | Values |
|---|---|
| Stage | concept, prototype, pilot, production |
| Connectivity | offline_capable (never needs a server for its core job), intermittent_tolerant (stores and syncs), always_on |
| Low-resource fit | proven (used in a low- or middle-income setting), plausible (could work, not yet shown), unlikely (needs infrastructure those settings rarely have) |
| Device floor | the least hardware it needs, from a basic feature phone to a GPU server |
| Languages | languages its content is available in |
| Where used | countries and income group |
| Evidence | strongest evidence found: RCT, quasi-experimental, descriptive or none |
| Infrastructure complexity | low, moderate, high, n/a or not_found (see below) |
| Health area | up to three areas the tool addresses, such as TB, maternal and newborn, or mental health |
| Regulatory status | named approvals (FDA, CE, NMPA or national), None found, or Not a medical device |
| Verification | verified, secondary or unverified, plus sources and a last-verified date |

**Further fields, filled where we have them and mostly blank for now:** whether it informs a clinical decision, where the model runs, openness of code, weights and training data, interface and voice languages, implementer and scale, and evidence detail.

Carl's four 0 to 5 scores stay on his rows as Current AI provided them. We don't combine them, or anything else, into one overall score, and we don't use them to rank tools. The team agreed on 8 November 2026 that a composite score would compare unlike tools and imply more confidence than the evidence supports.

## Verification and not_found

- **Verified:** checked against a primary source such as the tool's own site, a paper or a ministry report.
- **Secondary:** supported by news or a third-party report.
- **Unverified:** not checked yet. No rows are unverified as of 26 December 2026: 387 of the 510 tools are verified and 123 are secondary. In the final pass, rows that named a category rather than a product were replaced with named products, rows that combined several products were split, and duplicates were merged.

A blank field means nobody has researched it yet. `not_found` means we searched and found no source. That difference is what lets us call a gap real. For example, our searches of published studies since 2019 returned none on voice-to-form tools for community health workers.

**Spot-check (21 December 2026).** We drew 20 rows at random, 10 from our search and 10 from Carl's list, and checked stage, countries and function against sources. 13 of 20 matched fully: 7 of 10 from our search and 6 of 10 from Carl's list. Of the seven that didn't, one was filed under the wrong function, three had countries the sources didn't support or left out, one had an out-of-date stage, one had both a wrong stage and unsupported countries, and two were placeholder or merged rows that can't be checked as single tools. The three errors in our rows were fixed; the four in Carl's rows are flagged for review.

## Infrastructure complexity

What an organisation has to set up and run to put a tool into use. We rate it by what the **adopting programme** has to stand up, not what the end user sees: a WhatsApp bot is simple for a mother but moderate if the programme must link it to a national register. Connectivity has its own column, so it doesn't count here. A tool takes the highest level that any part of it triggers.

- **Low:** runs on phones, tablets or ordinary laptops, or on a service someone else runs (cloud app, SMS, voice line, WhatsApp). Small models, about 2 billion parameters or less, on a phone or laptop.
- **Moderate:** needs any of a server or database the programme hosts (CHT, DHIS2, OpenMRS); a link to a health information system or register; a dedicated device per user or site; a staffed call centre; or a 4 to 9 billion parameter model needing about 16 GB of RAM or a small GPU.
- **High:** needs GPU servers; imaging or lab equipment; a hospital EHR or imaging archive; national infrastructure run by government (national ID, health information exchange, national telemedicine); or drone networks.
- **n/a:** not deployed software (datasets, benchmarks, standards, studies).
- **not_found:** we read the tool's source and couldn't tell.

Ratings were made on 20 December 2026 from each row's existing fields, or from the tool's own source where those were too thin. Ratings for Carl's rows are provisional because they rely on fields not yet checked against sources.

## How the heatmap reads

The heatmap gives each function a plain verdict, using these rules in order:

1. **Underserved:** 3 tools or fewer.
2. **Few proven in low-resource settings:** 2 or fewer tools proven in low- or middle-income settings.
3. **Mostly pilots:** under 40% of tools in production.
4. **Covered:** none of the above.

The verdicts count tools. They say nothing about whether the tools are good.

## Limitations

- **A snapshot.** Each row has a last-verified date.
- **Search budget.** The November sweep covered the thin functions fully but ran out of searches while re-checking the established ones, so those functions may be missing tools.
- **What can be found.** Many tools for community health workers exist only in NGO or ministry reports, which are harder to search than papers, code or model libraries. We searched mainly in English.
- **AI-assisted research.** Agents can be wrong. Every field they filled cites a source, we sent back work that relied on general knowledge, and we spot-checked a random sample (above). Errors will remain.
- **Approved devices.** For many devices approved only in China, the approval record is the only source, so their use and performance are marked not_found.
- **One function per tool.** Tools that do several jobs sit under their main one, so counts per function understate breadth.
- **Uneven evidence fields.** Evidence strength is filled mostly for tools from our search, so strong-evidence counts undercount Carl's rows.

## How to reproduce

1. Start from the tool list (the `gap-map-v0_1` sheet). Its README tab defines every column and value.
2. Run the literature and model search in this folder: `python sweeps/health/sweep.py --since 2019`. It uses only the Python standard library and needs no API keys. See `README.md` here.
3. Each run writes a dated CSV of leads, each marked as a known tool or a new lead. New leads still need a person or an agent to name the tool and fill its fields.

If you know a tool we missed or got wrong, open an issue on this repository.

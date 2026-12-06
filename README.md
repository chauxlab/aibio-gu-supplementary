# Supplementary material — AI-Driven Biomarker Discovery in Genitourinary Oncology

This repository is the supplementary material for the integrative review:

> Chaux A, Britos P. **Artificial Intelligence–Driven Biomarker Discovery in Genitourinary Oncology: An Integrative Review.** *Medical Research Archives*. 2026;14(11). doi:[10.18103/mra.2026.0777](https://doi.org/10.18103/mra.2026.0777)

Published open access on 2026-11-30: https://esmed.org/MRA/mra/article/view/8055

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22928227.svg)](https://doi.org/10.5281/zenodo.22928227)

It documents the full review process behind the manuscript — protocol, search strategies, screening decisions, data extraction, and critical appraisal — for the complete corpus of **507 included studies**, of which the manuscript itself cites a curated, representative subset (69 references; see `manuscript/`).

No full-text PDFs are hosted in this repository. Every included and excluded study is identified by DOI and/or a direct link to the publisher/repository record (`primary_url` column in the screening files), so the original article can be retrieved from its source of record.

## Contents

| Folder | Contents |
|---|---|
| `protocol/` | Full review protocol: PCC framework, eligibility criteria, search equations, appraisal and extraction plan. |
| `search/` | Combined database search corpus (MEDLINE + Europe PMC, RIS format, n=697 unique records) and the citation-tracking (backward/forward) search that identified 107 additional includes. |
| `screening/` | Title/abstract and full-text screening outcomes: `included-studies.csv` (n=507, with DOI and source link) and `excluded-full-text.csv` (n=36, with exclusion reason). |
| `prisma/` | `prisma-counts.csv` — exact n at every PRISMA 2020 stage, both search arms (database search and citation tracking), including the 100 database records for which full text could not be retrieved (with reason). |
| `extraction/` | Full data-extraction dataset (n=507) and its codebook. |
| `risk_of_bias/` | Full critical-appraisal dataset (MMAT 2018 + PROBAST + TRIPOD+AI, n=507) and its codebook. |
| `logs/` | Decision log and workflow log documenting methodological decisions made during screening, appraisal, and extraction (both authors acted as the two independent reviewers referenced throughout). |
| `manuscript/` | `AIBIO_GU_MANUSCRIPT_MRA_accepted.md`: the version accepted in *Medical Research Archives* (blinded format, AMA superscript citations; Figure 1 as `PRISMA_2020_AIBIO_GU_r1.png`); the version of record is the published article. `AIBIO_GU_MANUSCRIPT.md` and `PRISMA_2020_AIBIO_GU.png`: the earlier pre-submission version, kept for provenance. Also the RIS file for the 69 references cited in the text. |
| `AIBIO_GU_synthesis_summary.md` | Narrative synthesis and mapping tables (tumor site × data modality × clinical purpose) underlying the manuscript's Results section. |

## Review design

- **Type:** Integrative review (Whittemore & Knafl, 2005).
- **Databases:** MEDLINE (via PubMed) and Europe PMC, searched independently by tumor site on 2026-09-09; a supplementary citation-tracking search (Europe PMC) was executed on 2026-09-23.
- **Screening:** Independent double screening (title/abstract and full text) by the two authors, with consensus resolution of discrepancies.
- **Appraisal:** MMAT 2018 for all studies; PROBAST and TRIPOD+AI additionally applied to prediction-model studies.
- **Corpus:** 507 studies included (400 from database searching, 107 from citation tracking) out of 697 unique database records and 4,185 unique citation-tracking records screened.

## Status

Published in *Medical Research Archives* (European Society of Medicine), Volume 14, Issue 11, on 2026-11-30 (DOI [10.18103/mra.2026.0777](https://doi.org/10.18103/mra.2026.0777); submission MRA-2026-0777, accepted 2026-11-02). The article's Data Availability statement points to this repository and to its Zenodo concept DOI. The manuscript files in `manuscript/` are the accepted version; the version of record is the one published by the journal.

## Citing this repository

If you reuse this material, please cite the published article (Chaux A, Britos P. *Med Res Arch*. 2026;14(11). doi:10.18103/mra.2026.0777) and, for the dataset itself, this repository's Zenodo record: https://doi.org/10.5281/zenodo.22928227 (concept DOI, always resolving to the latest archived version).

## License

Data and documentation in this repository are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). No third-party copyrighted full texts are included.

# Screening Record — Metaverse Trust Models Systematic Review

Supplementary material for a paper under double-blind review at IEEE TPS 2026.

This repository contains the complete screening record for the July 2026
search-update phase of a PRISMA 2020 systematic review of trust models for
the Metaverse (review window: January 2002 – June 2026).

## Contents

| File | Description |
|---|---|
| `screening_record.csv` | All 496 update-phase records with per-record screening decisions and exclusion reasons |
| `included_studies.csv` | The 83 included update-phase studies with theme labels (convenience extract; matches Appendix B of the paper) |

## `screening_record.csv` columns

- `id` — record number
- `title`, `year`, `venue`, `source_db`, `url_or_doi` — bibliographic metadata.
  `source_db` values: `Google Scholar`, `arXiv`, `IEEE Xplore`; `seed` denotes
  records identified through expert knowledge and citation searching; blank
  denotes database-export records where the source field was not captured
- `stage` — `identified`, or `duplicate` (removed before screening; the
  duplicate's counterpart is named in `notes`)
- `ta_decision` — title/abstract screening decision (`include` / `exclude`)
- `ft_decision` — eligibility assessment decision (`include` / `exclude` /
  `n/a` for duplicates). Where the full text was not accessible, eligibility
  was assessed from title and abstract metadata; such records are marked in
  `notes` (a limitation stated in the paper, Sec. II)
- `exclusion_reason` — (a) no trust dimension; (c) out of scope (not virtual
  environments); non-archival; outside review window
- `notes` — screening annotations, including duplicate cross-references and
  borderline-inclusion flags

## Theme labels (`included_studies.csv`, Appendix B of the paper)

ZT = zero trust · BC = blockchain/Web3/virtual assets ·
ID = identity/authentication · RP = reputation ·
AI = AI agents/generative AI · BH = behavioral ·
SR = survey/review · OT = other. Labels are multi-valued (`/`-separated).

## Counts (matching Fig. 1 of the paper)

496 identified → 6 duplicates removed → 490 screened → 295 excluded at
title/abstract → 195 assessed for eligibility → 112 excluded → 83 included.
The paper's final corpus of 149 combines these 83 with 66 studies from the
initial (October 2024) search phase, which are cited in the paper itself.

## Search protocol

Full query strings per database and retrieval dates are given in Appendix A
of the paper.
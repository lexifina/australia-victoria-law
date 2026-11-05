# How this Victoria catalogue was made

This repository holds catalogue and legal-system facts only. It contains no law text. The baseline catalogue was collected on 30 October 2026, with repealed/revoked entries collected on 31 October 2026. Two entries were refreshed on 5 November 2026.

## Catalogue refresh

| Entry | Previous version / date | Refreshed version / date |
| --- | --- | --- |
| Crimes Act 1958 | 323 / 2026-09-30 | 324 / 2026-11-01 |
| Fair Work (Commonwealth Powers) Act 2009 | 012 / 2019-05-31 | 013 / 2026-11-01 |

Both official version rows say "1 Nov 2026". The catalogue publisher commit uses that source date and an explicit In-force-basis trailer. The version lists do not identify the amending Act. No such attribution is inferred.

The append starts at published main `244d073b133f5982ed62beb4de44f93c14229dbd` and adds the catalogue commit `15c9be02d858783606999dbf7fb78174a50122eb`, followed by one closing commit with `Kind: documentation`. Every earlier commit and published tag remains unchanged. The closing documentation does not alter the catalogue entries.

## Sources

| Source | Address | Retrieved | Scope and licence |
| --- | --- | --- | --- |
| Victorian legislation website (Office of the Chief Parliamentary Counsel): Acts in force, version history of each Act | <https://www.legislation.vic.gov.au/in-force/acts> | 2026-10-30 | Facts only (title, act number, authorised version number and its in-force date); no text of any Act or page is reproduced |
| Victorian legislation website (Office of the Chief Parliamentary Counsel): statutory rules in force, version history of each rule | <https://www.legislation.vic.gov.au/in-force/statutory-rules> | 2026-10-30 | Facts only (title, rule number, authorised version number and its in-force date); no text of any rule or page is reproduced |
| Victorian legislation website (Office of the Chief Parliamentary Counsel): repealed Acts, version history of each | <https://www.legislation.vic.gov.au/repealed-revoked/acts> | 2026-10-31 | Facts only (title, number, authorised version number and its in-force date, and the repealed or revoked label on its page); no text of any Act, rule or page is reproduced |
| Victorian legislation website (Office of the Chief Parliamentary Counsel): revoked statutory rules, version history of each | <https://www.legislation.vic.gov.au/repealed-revoked/statutory-rules> | 2026-10-31 | Facts only (title, number, authorised version number and its in-force date, and the repealed or revoked label on its page); no text of any Act, rule or page is reproduced |
| Wikidata | <https://www.wikidata.org/wiki/Q36687> | 2026-10-30 | CC0 1.0 |
| Victorian legislation website: Crimes Act 1958 catalogue | <https://www.legislation.vic.gov.au/in-force/acts/crimes-act-1958> | 2026-11-05 | Facts only: title, act number, authorised version number and in-force date; no law text. |
| Victorian legislation website: Fair Work (Commonwealth Powers) Act 2009 catalogue | <https://www.legislation.vic.gov.au/in-force/acts/fair-work-commonwealth-powers-act-2009> | 2026-11-05 | Facts only: title, act number, authorised version number and in-force date; no law text. |

## Approved tools

Every changed shared tool was compared byte for byte with that revision's shipped form: UTF-8 with LF newlines and private-marked passages removed by its approved docs_files rule. Unchanged jurisdiction-specific tools retain their published bytes.

- Corpus SHA-256: `d6d4916865dd742e13514b3c3095fcf02b3251fb528b4aa03aace01ec72cd923`.
- Builder blob hashes (`git hash-object` of shipped files): `tools/build.py` `5b3be77557d5c14d270c489de8a126c0438c8e52`, `tools/check_repo.py` `e340718c28cd5b0edbe37bdeab1aac31427ada66`, `tools/on.py` `4a8aa1c9a5e6bd8cc831b90a6e68c5a6f448a13c`.

## Checks actually run

Both the published baseline tools/check_repo.py and the approved v1c tools/check_repo.py passed against this refreshed catalogue and its corpus. These results were obtained before this final documentation was written; the final documentation commit preserves the same catalogue state.

| Gate | Observed count |
| --- | ---: |
| acts | 5 |
| versions | 5374 |
| mismatches | 0 |
| trailer_errors | 0 |
| missing_in_force | 0 |
| merges | 0 |
| backwards | 0 |
| future_dated | 0 |

The history check reads each version on its source date and the preceding day. Separately, independent expressions over the official server-rendered HTML match all five metadata fields for both refreshed entries; 31 October still selects the unchanged previous versions. Comparisons of the published and approved readers, final-head checks, and the privacy audit are recorded in the accompanying review evidence.

Two independent parses were byte-identical. No full-history rebuild comparison is claimed: this is an append to existing published history.

## Model use and limits

The code that builds this repository was written with AI tools. No model output is used as legal text.

The existing catalogue tooling was authored under Lexifina's direction as recorded in the published history. Authorised legislation remains outside this metadata-only record.

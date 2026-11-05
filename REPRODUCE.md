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

The shared tools below come from [world-law-ops v1c main 3d49b9e](https://github.com/lexifina/world-law-ops/tree/3d49b9e76aee06d9eaf4746ba9b43d8890a6cd25/gitlaw_common), full revision `3d49b9e76aee06d9eaf4746ba9b43d8890a6cd25`. Every changed shared tool was compared byte for byte with that revision's shipped form: UTF-8 with LF newlines and private-marked passages removed by its approved docs_files rule. Unchanged jurisdiction-specific tools retain their published bytes.

| Shipped file | Approved source path | Actual shipped Git blob |
| --- | --- | --- |
| tools/REPRODUCE.template.md | gitlaw_common/REPRODUCE.template.md | `2aefa31733346a960995610ad8745d04c9e41cd7` |
| tools/SCHEMA.md | gitlaw_common/SCHEMA.md | `215d9818115ffcec91ded9bee50c1a43eb1103d4` |
| tools/append.py | gitlaw_common/append.py | `d851381e4778d2b1eab9543ac80b7215fbe8957c` |
| tools/build.py | gitlaw_common/build.py | `5b3be77557d5c14d270c489de8a126c0438c8e52` |
| tools/check_repo.py | gitlaw_common/check.py | `e340718c28cd5b0edbe37bdeab1aac31427ada66` |
| tools/corpus_images.py | gitlaw_common/corpus_images.py | `c4c71cb510a8cd857a708a0f34d2e6d8e991dfaa` |
| tools/corpus_jurisdiction.py | gitlaw_common/corpus_jurisdiction.py | `3675b8a6c8e2ce16cc1cc3fb40c31188143483b3` |
| tools/corpus_paths.py | gitlaw_common/corpus_paths.py | `ebe9d630765d8b31c34465bbd7a983db64943d67` |
| tools/corpus_standard.py | gitlaw_common/corpus_standard.py | `cd020dfb6cd6cad8b6e02c07bf71047199c42421` |
| tools/corpus_tables.py | gitlaw_common/corpus_tables.py | `63602f4ca1d4220895099d13e8d99c440f1db856` |
| tools/current_text.py | gitlaw_common/current_text.py | `45ac18dd45124a1469b429aa1ce0928ea2b42cf4` |
| tools/on.py | gitlaw_common/on.py | `4a8aa1c9a5e6bd8cc831b90a6e68c5a6f448a13c` |
| tools/provision_index.py | gitlaw_common/provision_index.py | `d7bc60b24946cbb215dfb66df0be9214728a23c6` |
| tools/publish_marker.py | gitlaw_common/publish_marker.py | `0b6356007d7c1367b5b9135253788a60caec3354` |
| tools/published_parts.py | gitlaw_common/published_parts.py | `65ef0299566cb209d9e5e3caa251cf6f743c3e4d` |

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

The existing catalogue tooling was authored under Lexifina's direction as recorded in the published history. GPT-6 wrote the job-local refresh and documentation wrappers, including the explicit source-date trailer. No model wrote, translated, corrected or reconstructed law text, and no model runs in the builder. Authorised legislation remains outside this metadata-only record.

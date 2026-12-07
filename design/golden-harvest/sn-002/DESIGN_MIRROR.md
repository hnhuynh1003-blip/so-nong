# SN-002 — Design Mirror / evidence register

Final media review historical author evidence, not a new runtime test or independent QA. Refer to SOURCE_IDENTITIES.tsv and private package. Chromium 144.0.7559.96; Playwright set_content; static author-controlled fixtures, DPR 1; conservative composited-background samples and Tab order. Original functional-card baseline 122/122 matched; final media package verified 134/134 SHA-256 and ZIP CRC during archival. Original media review confirmed only GH-15/16 changed; pixel difference outside those two cards at 390px zero (with stated tolerance). No original bytes changed during archive.

| Check | Result |
|---|---|
| Layout/state fixture cases | 17/17 PASS |
| Pairwise bounds | 612/612 PASS |
| Text contrast samples | 365/365 PASS; min 5.452:1 |
| Icon contrast samples | 393/393 PASS; min 3.28:1 |
| Focus/order samples | 55/55 PASS |
| Target size | min 48x48 in checked samples |
| Horizontal overflow, missing image load, external requests, console errors in checked fixtures | none reported |
| Three primary actions in initial 360/390/430 viewport | PASS |

Cases: 360,390,430,320,390 text 150%; long, invalid weight, loading, missing weight, multiple, no session, offline, permission, photo fallback, read error, save error, stale weight. Evidence files and scripts remain in private ZIP. No full WCAG claim.

| Finding | Priority | Disposition |
|---|---|---|
| Flat illustrations inconsistent with photo-led cards | P1 | GH-15/16 replaced; final visual specimen frozen by Owner |
| Winged cash contained readable denomination or duplicated receive action | P1 | clean fictional paper, no readable amount; prior bad art excluded |
| GH-16 photo generation failed | P1 | independent original 3D still life accepted as current design reference, not photograph; a specifically photographic master remains optional separate art decision, not fabricated |
| Layout/contrast regression | P1 | 17 static cases passed |
| GH-09 carton subject mismatch | P2 | retained visual specimen; explicit brief deviation waiver or replacement remains separate |
| Asset rights/publication | P1 before release | private masters, derivatives, artwork and source screenshots withheld; no release/public art license inferred |
| Device and elderly usability, screen reader, durable save/resume, offline, storage isolation, business routes, finance and restore | P0/P1 before runtime release | NOT TESTED; require future authorization, actual runtime and QA |

DUDU Product Design / Design Mirror pin bac0a8195e04119e589e8e0d063929aef7e66a08. Original review used direct rendered comparisons. No external skills installed or scripts run from external resources. No product source or app changes; no independent QA asserted.

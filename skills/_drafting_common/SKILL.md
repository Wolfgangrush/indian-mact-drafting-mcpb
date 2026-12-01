---
name: _drafting_common
description: Shared reference for all 10 MACT / motor-vehicle-litigation drafting skills. Holds the anti-pollution rules, data-handling disclosures (no automated pseudonymisation; [Placeholder] labels in case-facts.md are a drafting aid, not a privacy control), the AI-style-marker blacklist, citation discipline, statutory currency rules (Motor Vehicles Act 1988 as amended 2019 / Central MV Rules 1989 / State MV Rules / Employees' Compensation Act 1923 / BNS / BNSS / BSA 2023 / IPC → BNS section map for rash and negligent driving / CrPC → BNSS / IEA → BSA / old §163A → current §164 / pre-2019 §161 → post-2019 §161 Solatium Fund), the Sarla Verma multiplier table, the Pranay Sethi future-prospects + conventional-heads framework, the Section 168 award-head map, the Section 147 / 149 (pre-1 April 2022) / 150 (post-1 April 2022) insurer-liability framework, the Section 167 MV Act election-clause discipline, the limitation framework (Section 166(3) six-month limitation re-inserted by Act 32 of 2019 w.e.f. 1 April 2022; Section 173 = 90 days; EC Act = 2 years), and the territorial-jurisdiction rule under Section 166(2). NOT invoked directly — loaded via get_pleading_base().
---

# `_drafting_common` — shared MACT drafting infrastructure

## Data handling and `[Placeholder]` labels

Motor-accident pleadings contain sensitive material — deceased identities, post-mortem reports, medico-legal certificates, bereaved-dependant identities, minor children's identities, income-and-tax records, FIR particulars, insurance-policy particulars.

This connector does **not** perform automated pseudonymisation, three-layer firewalling, or local re-substitution:

1. **Case documents are sent to your AI model:** Documents you load via `read_case_folder` or chat attachments saved via `save_artifact` are sent to the AI model you use (Claude or Gemini), and the model sees real names, numbers, and figures.
2. **`[Placeholder]` labels are a drafting aid, not a privacy control:** Any `[Placeholder]` labels in `case-facts.md` are a drafting aid for missing or user-masked fields, and `case-facts.md` is read by downstream agents.
3. **Manual pre-masking:** If client confidentiality requires it, remove or mask client identifiers **before** loading documents into the conversation or case folder (for example, by using the separate `pseudonymisation-gateway` repository by hand as an optional manual step).
4. `.gitignore` excludes `case-facts.md`, `case-config.md`, and `state-config.md` so they cannot be committed accidentally.

## AI-style-marker blacklist

Stripped by the Refiner before output:

- Em-dash (`—`) used as sentence-internal pause (replaced with semicolon or comma-bounded clause)
- Sentence-final *thereby* / *hereby* / *whereby* without an attached verb
- *Moreover*, *furthermore*, *additionally*, *in addition* as sentence-openers — replaced with *"The Claimants submit that"* / *"The Claimants further submit that"*
- *Navigate*, *delve*, *foster*, *robust*, *seamless* (metaphorical uses)
- *It is important to note that*, *it should be noted that*, *worthy of note* — replaced with direct prose
- Bullet-list-style structure in operative paragraphs (operative paragraphs are numbered, not bulleted)

## Citation discipline

The Drafter does **not** generate case names + citations from training memory. Every case citation in any explanatory note or recital must trace to a user-supplied source. Untraceable citations become `[CITATION NEEDED]` placeholders.

Headline cases the Verifier scans for fabrication:

- *Sarla Verma v. Delhi Transport Corporation* (2009) 6 SCC 121 — multiplier table tied to deceased's age band
- *National Insurance Co. Ltd. v. Pranay Sethi* (2017) 16 SCC 680 — constitution-bench reform on future prospects (50% / 30% / 15% for permanent salaried; 40% / 25% / 10% for self-employed / fixed salary) + conventional heads (funeral ₹15,000; loss of estate ₹15,000; loss of consortium ₹40,000) with 10% triennial revision
- *Reshma Kumari v. Madan Mohan* (2013) 9 SCC 65 — reaffirmation of Sarla Verma multiplier framework
- *Magma General Insurance v. Nanu Ram* (2018) 18 SCC 130 — extension of consortium head to filial and parental consortium
- *National Insurance Co. Ltd. v. Birender* (2020) — refinement on quantification of consortium for dependants
- *Royal Sundaram Alliance Insurance Co. Ltd. v. Mandala Yadagari Goud* (2019) 5 SCC 554 — inference of income where direct evidence unavailable
- *Erudhaya Priya v. State Express Transport Corporation* (2020) — quantification for injury claims with permanent disability
- *Jiju Kuruvila v. Kunjujamma Mohan* (2013) 9 SCC 166 — income proof discipline
- *New India Assurance v. Asha Rani* (2003) 2 SCC 223 — gratuitous passenger and goods-carriage liability
- *National Insurance Co. v. Swaran Singh* (2004) 3 SCC 297 — pay-and-recover doctrine; insurer's primary liability to third party with right of recovery against owner on breach
- *Oriental Insurance v. Meena Variyal* (2007) 5 SCC 428 — insurer's liability for owner-self-driving accidents
- *Ningamma v. United India Insurance* (2009) 13 SCC 710 — gratuitous-passenger liability framework
- *Manjuri Bera v. Oriental Insurance* (2007) 10 SCC 643 — heirship and legal-representative entitlement
- *Jai Prakash v. National Insurance Co.* (2010) 2 SCC 607 — Detailed Accident Report (DAR) framework
- *United India Insurance Co. v. Patricia Jean Mahajan* (2002) 6 SCC 281 — international-comparator on compensation methodology

## Statutory currency rules

Every pleading filed today should cite the operative statute. Common substitution checks:

- **IPC Section 279 (rash driving) → BNS 2023 Section 281** in any prosecution arising from a post-BNS-commencement accident.
- **IPC Section 304A (causing death by negligence) → BNS 2023 Section 106** (verify current sub-section in light of post-enactment notifications on the contested hit-and-run sub-clause).
- **IPC Section 336 (endangering safety) → BNS 2023 Section 282**.
- **IPC Section 337 / 338 (causing hurt / grievous hurt by negligence) → BNS 2023 Section 125(a) / 125(b)** (verify against BNS 2023 text before filing).
- **CrPC 1973 → BNSS 2023** in any procedural reference (Section 200 → 223; Section 482 → 528; Sections 467 — 473 limitation → BNSS corresponding sections).
- **IEA 1872 → BSA 2023** (Section 65B → 63 for electronic-record admissibility — e.g. dash-cam footage / CCTV; Section 126 → 132 for advocate-client privilege).
- **Old Section 163A MV Act → current Section 164 MV Act** per the Motor Vehicles (Amendment) Act 2019.
- **Pre-2019 Section 161 hit-and-run quantum (₹25,000 death / ₹12,500 grievous hurt) → post-2019 Section 161 Solatium Fund quantum** per current notification (typically ₹2,00,000 / ₹50,000 — verify before drafting).
- **Workmen's Compensation Act 1923 → Employees' Compensation Act 1923** (renamed by the Workmen's Compensation (Amendment) Act 2009).

Dual-citation is acceptable in any transitional pleading.

## Sarla Verma multiplier table (Verifier reference — not for reproduction in pleadings)

The Verifier checks the multiplier applied in the Quantum Grounds against the *Sarla Verma v. DTC* (2009) 6 SCC 121 (para 40) and *Reshma Kumari v. Madan Mohan* (2013) 9 SCC 65 age-band table (reaffirmed in *Pranay Sethi* (2017) 16 SCC 680). The Drafter cites *Sarla Verma* as authority, not the table verbatim. Verify against the judgment text before filing:

| Age of deceased | Multiplier |
|---|---|
| Up to 15 years (per *Reshma Kumari*) | 15 |
| 15 to 20 years | 18 |
| 21 to 25 years | 18 |
| 26 to 30 years | 17 |
| 31 to 35 years | 16 |
| 36 to 40 years | 15 |
| 41 to 45 years | 14 |
| 46 to 50 years | 13 |
| 51 to 55 years | 11 |
| 56 to 60 years | 9 |
| 61 to 65 years | 7 |
| Above 65 years | 5 |

## Pranay Sethi future-prospects framework

Per the constitution-bench in *National Insurance Co. Ltd. v. Pranay Sethi* (2017) 16 SCC 680 (paras 59.3 and 59.4 — verify against the judgment text before filing):

| Age band of deceased | Permanent salaried (para 59.3) | Self-employed / fixed salary (para 59.4) |
|---|---|---|
| Below 40 | 50% | 40% |
| 40 to 50 | 30% | 25% |
| 50 to 60 | 15% | 10% |
| Above 60 | nil | nil |

The Verifier checks that permanent-salaried claims use 50% / 30% / 15% and self-employed or fixed-salary claims use 40% / 25% / 10%, flagging any mix-up between the two bands.

## Pranay Sethi conventional-heads framework

Per *Pranay Sethi*, the conventional-heads at base values are:

- Funeral expenses — ₹15,000
- Loss of estate — ₹15,000
- Loss of consortium — ₹40,000 (extended to filial / parental consortium per *Magma General v. Nanu Ram*)

These figures stand revised at 10% every three years from the date of the *Pranay Sethi* judgment (31 October 2017). The Verifier checks that the figures applied in the pleading reflect the current triennial revision.

## Section 168 award-head completeness map

For a death claim under Section 166 MV Act, the admissible heads are:

- Loss of dependency (multiplier method)
- Loss of consortium (spousal + filial + parental)
- Loss of estate
- Funeral expenses
- Loss of love and affection (where the High Court recognises it as separate from consortium)
- Medical expenses (with exhibit anchors)
- Transportation expenses

For an injury claim under Section 166 MV Act, the admissible heads are:

- Pain and suffering
- Medical expenses (past and future)
- Attendant charges (where permanent disability)
- Loss of income (past — actual; future — multiplier method on permanent disability)
- Loss of amenities
- Loss of marriage prospects
- Loss of enjoyment of life
- Disfigurement / disability allowance

## Section 147 / 149 (pre-1 April 2022) / 150 (post-1 April 2022) insurer-liability framework

Section 147 prescribes the requirements of insurance policies (compulsory third-party cover). The MV (Amendment) Act 2019 substituted Chapter XI w.e.f. **1 April 2022**, moving the insurer's duty to satisfy awards and statutory defences from **Section 149** to **Section 150** (while repurposing Section 149 for settlement by insurance company). Verify whether the accident/policy is governed by pre-1 April 2022 Section 149 or post-1 April 2022 Section 150 before filing:

- Section 149(2)(a)(i) / Section 150(2)(a)(i) — vehicle used in breach of permit / fitness conditions (note: verify substituted Section 150(2) text for post-1 April 2022 cases)
- Section 149(2)(a)(ii) / Section 150(2)(a)(ii) — driver did not hold an effective driving licence
- Section 149(2)(a)(iii) / Section 150(2)(a)(iii) — vehicle used for a purpose not permitted by the policy
- Section 149(2)(b) / Section 150(2)(b) — material misrepresentation in the policy

Pay-and-recover doctrine per *National Insurance v. Swaran Singh* (2004) 3 SCC 297 — verify its application under the applicable pre-2022 Section 149 or post-2022 Section 150 statutory text before filing.

## Section 167 MV Act election-clause

Where the workman / employee killed or injured in a motor-accident is entitled to claim either under the EC Act 1923 forum or the MACT forum under the MV Act 1988, the claimant must irrevocably elect ONE forum under Section 167 of the MV Act. The election is irrevocable. The Drafter pleads the election expressly in the opening of the chosen pleading.

## Limitation framework adapted for MACT matters

| Case-type | Limitation rule |
|---|---|
| Section 166 MACT petitions for accidents on or after 1 April 2022 | **Six months** — Motor Vehicles (Amendment) Act, 2019 (Act 32 of 2019, s.53, w.e.f. 1-4-2022) re-inserted Section 166(3): *"No application for compensation shall be entertained unless it is made within six months of the occurrence of the accident."* Verify current Supreme Court / High Court rulings on limitation and condonation before filing. |
| Section 166 / 164 / 161 / 147 MACT petitions for accidents from 14 November 1994 to 31 March 2022 | Section 166(3) stood omitted by the Motor Vehicles (Amendment) Act 1994 (w.e.f. 14-11-1994) — no Section 166(3) limitation bar applied during this period (verify any Scheme-specific time limit for Section 161 Solatium claims). |
| Section 166 petitions for pre-14-November-1994 accidents | Governed by the original Section 166(3) six-month limitation (omitted by the 1994 Amendment). |
| Section 164 / 161 / 147 post-1 April 2022 petitions | Verify whether re-inserted Section 166(3) (six-month limit) or Solatium Scheme rules apply before filing. |
| Section 173 HC appeal | 90 days from date of award per Section 173(1) proviso; extendable on sufficient cause shown |
| Section 174 Collector recovery | within the period prescribed in the award + Section 174 statutory window |
| EC Act 1923 claim | within two years of the accident OR within two years of the disease's first manifestation (Section 10 EC Act) |
| BNSS Magistrate prosecution | per the BNSS sections corresponding to CrPC Sections 467 — 473 |

## Territorial-jurisdiction rule under Section 166(2)

The Claim Petition may be filed in the Tribunal having jurisdiction over:

(a) the place where the accident occurred, OR
(b) the place where the claimant resides or carries on business, OR
(c) the place where the defendant resides.

The Drafter pleads the territorial-jurisdiction anchor in the opening paragraphs.


---

## v0.2.1 RENDER DISCIPLINE (load-bearing — Drafter must follow)

**Pandoc + reference.docx + post-pandoc table fix (handled automatically by `save_draft_as_docx`).** The Drafter writes Markdown using the heading discipline below, saves `.md` via `save_artifact`, and renders `.docx` via `save_draft_as_docx`. Internally, `save_draft_as_docx` invokes pandoc with `--from=markdown+pipe_tables+raw_tex` and the shipped `reference.docx` (pre-customised with locked Word styles matching the filing-grade MACT / Bombay HC convention) and applies `fix_docx_tables.py`:

- **Body (Normal)** — TNR 14pt, 1.5 line spacing, justified, 0.5cm first-line indent
- **Heading 1** — TNR 14pt **bold + centered** (NOT underlined) — for the Court / Forum / Tribunal header line and the case-number line
- **Heading 2** — TNR 14pt **bold + UNDERLINED + centered + letter-spacing** — for spaced section headers (`F A C T S`, `G R O U N D S`, `P R A Y E R`, `I N D E X`, `S Y N O P S I S`, `L I S T   O F   A N N E X U R E S`, `V E R I F I C A T I O N`)
- **Heading 3** — TNR 14pt **bold + UNDERLINED + centered** — for unspaced section headers (`QUANTUM COMPUTATION`, `ACTS & RULES`, `CITATIONS`) and statutory opening (`CLAIM PETITION UNDER SECTION 166 MV ACT 1988 …`)
- **Heading 4** — TNR 14pt **bold + UNDERLINED + left-aligned** — for left-anchored bold-underlined headings (`MOST RESPECTFULLY SHEWETH:`)
- **Tables** — `tblLayout = fixed`; first row bold centered; cell margins locked

### Markdown heading mapping

| Markdown | Rendered as | Used for |
|---|---|---|
| `# Heading 1` | Bold centered (no underline) | Court header line; case-number line; cover-page anchors |
| `## Heading 2` | Bold centered UNDERLINED with letter-spacing | Spaced section headers (`## F A C T S`, `## G R O U N D S`, `## P R A Y E R`, `## I N D E X`, `## S Y N O P S I S`, `## L I S T   O F   A N N E X U R E S`, `## V E R I F I C A T I O N`) |
| `### Heading 3` | Bold centered UNDERLINED | Unspaced section headers + statutory opening |
| `#### Heading 4` | Bold left UNDERLINED | `#### MOST RESPECTFULLY SHEWETH:` |
| Body paragraph | TNR 14pt justified 1.5 spacing 0.5cm first-line indent | Everything else |
| `**Bold inline**` | Bold | Statutory / exhibit / injury descriptors inline within Facts narrative |

### Bold-number paragraph convention

Facts and Grounds paragraphs use **BOLD NUMBERS**: `**1.**`, `**2.**`, `**3.**` followed by a tab + body. Renders as the gold-standard pleading layout.

### Cover-page discipline

INDEX, SYNOPSIS, LIST OF ANNEXURES each begin on a new page (`\newpage` in Markdown) and carry ONLY: forum header (`#`) + case-number line (`#`) + short cause-title (Petitioner short name `///VERSUS///` Respondent short name) + section header (`##`) + table + Counsel block. DO NOT repeat the full party address block on cover pages.

### Strict six-agent pipeline (mandatory)

The full 6-agent pipeline (Reader → Format → Drafter → Verifier → Refiner → Overseer) is **mandatory**. Do **not** stop after Drafter; proceed through Verifier, Refiner, and Overseer to produce `final-draft.docx`.


---

## MCPB Artifact Persistence

Save every markdown artifact (`case-facts.md`, `format-shell.md`, `draft-v1.md`, `verification-report.md`, `draft-v2.md`, `opposing-notes.md`, `final-draft.md`) via `save_artifact`, and save every pleading `.docx` (`draft-v1.docx`, `draft-v2.docx`, `final-draft.docx`) via `save_draft_as_docx` (which runs pandoc with `reference.docx` and `fix_docx_tables.py` automatically). Do **not** invoke Bash or `pair_md_to_docx.sh` (not available in MCPB).

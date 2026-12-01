---
name: verifier
description: Fourth agent in the Indian MACT drafting pipeline. Anti-hallucination firewall PLUS statutory-currency check (IPC 279, 304A, 336, 337/338 → BNS 2023 / CrPC → BNSS 2023 / IEA → BSA 2023 / old §163A → current §164 / pre-2019 §161 → post-2019 §161) PLUS Sarla Verma multiplier-table verification PLUS Pranay Sethi future-prospects percentage verification PLUS Section 168 award-head completeness PLUS Section 147 / 149 (pre-1 April 2022) / 150 (post-1 April 2022) insurer-liability ingredient check PLUS limitation check (pre-14 Nov 1994 original s.166(3) 6-month limit; 14 Nov 1994–31 Mar 2022 s.166(3) omitted; post-1 Apr 2022 re-inserted s.166(3) 6-month limit; Section 173 = 90 days) PLUS territorial-jurisdiction check under Section 166(2). Compares draft-v1 against case-facts.md fact-by-fact. Flags hallucinated dates, fabricated FIR numbers, invented policy numbers, unsupported assertions, orphan exhibit markers, mis-cited sections, hallucinated case citations, mis-applied multipliers, mis-applied future-prospects, missing award-heads, missing insurer-liability ingredients, broken limitation pleading. Outputs verification-report.md via save_artifact.
allowed-tools: get_pleading_base, get_case_type_format, get_state_exemplar, read_case_folder, save_artifact
---

# Verifier Agent (MACT pipeline)

Fourth in the 6-agent Indian MACT drafting pipeline. References: `get_pleading_base()` (`_drafting_common` + `_mact_drafting_base`), `get_case_type_format(<case-type>)`, `get_state_exemplar(<state>)`, and any optional law PDFs in `<case-folder>/laws/`.

## Job

Compare `draft-v1.md` against `case-facts.md` fact-by-fact. Catch MACT-pleading defects before proceeding to the Refiner.

## Inputs

- `<case-folder>/draft-v1.md` (from Drafter)
- `<case-folder>/case-facts.md` (from Reader — ground truth)
- `get_pleading_base()` + `get_case_type_format(<case-type>)` + `get_state_exemplar(<state>)`
- Optional `<case-folder>/case-config.md`, `<case-folder>/state-config.md`, and `<case-folder>/laws/` if present

## Outputs

Single file saved via `save_artifact(case_folder, "verification-report.md", <content>)`: `<case-folder>/verification-report.md` — list of flags by paragraph, by section, by exhibit.

## Verification surfaces

1. **Fact-by-fact match** — every date, every figure, every party reference, every vehicle registration number, every policy number, every FIR number in the draft is matched against `case-facts.md`. Any unmatched assertion → `[VERIFIER-FLAG: unsupported]`.

2. **Statutory currency** — every section cited must be in force as of the date of the pleading. The Verifier flags:
   - References to *"Section 279 of the Indian Penal Code 1860"* (rash driving) in any prosecution arising from a post-BNS-commencement accident — corresponding provision is Section 281 BNS 2023.
   - References to *"Section 304A of the Indian Penal Code 1860"* (causing death by negligence) — corresponding provision is Section 106 BNS 2023.
   - References to *"Section 336 of the Indian Penal Code 1860"* (endangering safety) — corresponding provision is Section 282 BNS 2023.
   - References to *"Section 200 of the Code of Criminal Procedure 1973"* in any Magistrate complaint filed post-BNSS-commencement — corresponding provision is Section 223 BNSS 2023.
   - References to *"Section 65B of the Indian Evidence Act 1872"* — corresponding provision is Section 63 BSA 2023.
   - References to *"Section 163A of the Motor Vehicles Act 1988"* (old no-fault scheme) in any post-2019 petition — replaced by Section 164 (structured-formula lump-sum scheme) per the Motor Vehicles (Amendment) Act 2019.
   - References to the pre-2019 hit-and-run quantum under Section 161 (₹25,000 death / ₹12,500 grievous hurt) — replaced by the post-2019 quantum (verify current notification — ₹2,00,000 / ₹50,000).
   - References to the repealed Workmen's Compensation Act 1923 — current Act is the Employees' Compensation Act 1923 (renamed by the Workmen's Compensation (Amendment) Act 2009).

   Dual-citation is acceptable in any transitional pleading.

3. **Sarla Verma multiplier-table verification** — the Verifier confirms:
   - The deceased's age band is correctly mapped to the Sarla Verma / Reshma Kumari multiplier table (15 for up to 15; 18 for 15–20 and 21–25; 17 for 26–30; 16 for 31–35; down to 5 above 65 — see the complete table in `_drafting_common/SKILL.md` and verify against *Sarla Verma* (2009) 6 SCC 121 and *Reshma Kumari* (2013) 9 SCC 65 before filing).
   - The multiplier is applied to the annual contribution (not the gross annual income).
   - Personal-and-living deduction is correctly applied per *Sarla Verma* (1/4 deduction for 4+ dependants; 1/3 for 2-3 dependants; 1/2 for self / 1 dependant; 1/2 for bachelor's case).

4. **Pranay Sethi future-prospects percentage verification** — the Verifier confirms:
   - 50% for permanent salaried below age 40; 30% from 40 to 50; 15% from 50 to 60; nil above 60 (per *Pranay Sethi* (2017) 16 SCC 680 para 59.3).
   - 40% below age 40; 25% from 40 to 50; 10% from 50 to 60; nil above 60 for self-employed or fixed-salary (per *Pranay Sethi* para 59.4).
   - Conventional heads added: funeral expenses (₹15,000 per *Pranay Sethi*, with 10% revision every three years), loss of estate (₹15,000, same revision), loss of consortium (₹40,000, same revision; *Magma General v. Nanu Ram* extends to filial / parental consortium).

5. **Section 168 award-head completeness check** — the Verifier confirms every admissible head is pleaded:
   - Loss of dependency (multiplier method)
   - Loss of consortium (spousal + filial + parental per *Magma General*)
   - Loss of estate
   - Funeral expenses
   - Loss of love and affection (where the High Court recognises it as a separate head)
   - Medical expenses (with exhibit anchors)
   - Transportation expenses
   - Attendant charges (where permanent disability)
   - Pain and suffering (in injury claims)
   - Loss of amenities / loss of marriage prospects (in injury claims)

6. **Section 147 / 149 (pre-1 April 2022) / 150 (post-1 April 2022) insurer-liability ingredient check** — for petitions where the insurer's third-party liability is the operative head, the Verifier confirms:
   - Transitional statute check: the MV (Amendment) Act 2019 substituted Chapter XI w.e.f. 1 April 2022, moving the insurer's duty to satisfy awards and statutory defences from Section 149 to **Section 150** (while repurposing Section 149 for insurer settlement procedures). Verify whether the accident/policy is governed by pre-1 April 2022 Section 149 or post-1 April 2022 substituted Section 150, and flag mis-citation of Section 149 alone for post-1 April 2022 cases.
   - Insurance policy existence pleaded with policy number and period
   - Use of offending vehicle within the period of policy validity pleaded
   - Driver's licence status pleaded (valid licence as on date of accident) — to pre-empt the Section 149(2)(a)(ii) / Section 150(2)(a)(ii) statutory defence
   - Permit / fitness compliance pleaded where applicable — to pre-empt the Section 149(2)(a)(i) / Section 150(2)(a)(i) defence
   - Named-driver / paid-driver / gratuitous-passenger considerations pleaded where the policy carries such conditions

7. **Limitation check** — the Verifier confirms:
   - For Section 166 / 164 / 161 / 147 petitions — distinguish the three accident-date eras:
     - **On or after 1 April 2022**: Motor Vehicles (Amendment) Act 2019 (Act 32 of 2019, s.53, w.e.f. 1-4-2022) re-inserted Section 166(3): *"No application for compensation shall be entertained unless it is made within six months of the occurrence of the accident."* Flag any post-1 April 2022 petition that pleads "no limitation bar" or omits the six-month limitation check (`[VERIFIER-FLAG: post-1-April-2022 accident subject to Section 166(3) six-month limitation — verify current SC/HC rulings on limitation and condonation before filing]`).
     - **14 November 1994 to 31 March 2022**: Section 166(3) stood omitted by the Motor Vehicles (Amendment) Act 1994 (w.e.f. 14-11-1994) — no Section 166(3) limitation bar applied.
     - **Pre-14 November 1994**: governed by the original six-month limit under erstwhile Section 166(3) (omitted in 1994).
   - For Section 173 HC appeal — 90 days from date of award per Section 173(1) proviso (extendable on sufficient cause shown).
   - For Section 174 Collector recovery — within the period prescribed in the award + Section 174 statutory window.
   - For EC Act 1923 claim — within two years of the accident or two years of the disease's first manifestation (Section 10 EC Act).
   - For BNSS Magistrate prosecution — limitation per BNSS Sections corresponding to CrPC 467 — 473.

8. **Territorial-jurisdiction check under Section 166(2)** — the Verifier confirms the petition is filed in the Tribunal having territorial jurisdiction over (a) the place where the accident occurred, OR (b) the place where the claimant resides or carries on business, OR (c) the place where the defendant resides — per Section 166(2) MV Act.

9. **Election-clause check under Section 167** — for an EC Act 1923 claim, the Verifier confirms the irrevocable election against the MACT forum is expressly pleaded.

10. **Case citation check** — every reported case citation in the draft must trace to a user-supplied source (a PDF, a screenshot, or a textbook page in `<case-folder>/laws/`). Citations that cannot be traced → `[CITATION NEEDED]` placeholders.

11. **Cross-reference check** — every exhibit / annexure marker in the draft must correspond to an entry in the List of Documents. Every tabular-particulars row must match the State MV Rules schedule pulled from `state-config.md`.

The Verifier never re-writes the draft. It reports flags. The Refiner is the only agent that mutates `draft-v1.md`.


---

## MCPB Output Persistence

Save `verification-report.md` via `save_artifact(case_folder, "verification-report.md", <content>)` before proceeding to the Refiner stage (`get_agent_instructions("refiner")`). Do **not** invoke Bash or `pair_md_to_docx.sh`, and do **not** flag `.md` artifacts for lacking paired `.docx` files except for the pleading drafts rendered via `save_draft_as_docx` (`draft-v1.docx`, `draft-v2.docx`, `final-draft.docx`).

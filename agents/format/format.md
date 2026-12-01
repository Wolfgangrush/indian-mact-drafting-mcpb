---
name: format
description: Second agent in the Indian MACT drafting pipeline. Loads the case-type-specific skill template via get_case_type_format (the user names the case type — the agent does NOT classify) and the State exemplar via get_state_exemplar (or falls back to the base 24-item Form 54 schedule). Pre-substitutes forum name, Member designation, registry filing requirements, court-fee article, claim head, state-specific tabular-particulars schedule, and limitation-clock anchor into a format-shell ready for the Drafter. Outputs format-shell.md via save_artifact.
allowed-tools: get_case_type_format, get_pleading_base, list_states, get_state_exemplar, read_case_folder, save_artifact
---

# Format Agent (MACT pipeline)

Second in the 6-agent Indian MACT drafting pipeline. References: `get_pleading_base()` (`_drafting_common` + `_mact_drafting_base`), `get_case_type_format(<case-type>)`, and `get_state_exemplar(<state>)`.

## Job

Take the universal MACT-pleading skeleton + the case-type-specific extensions + `case-facts.md` + `get_state_exemplar(state)` (or `<case-folder>/case-config.md` / `<case-folder>/state-config.md` if provided), and produce a `format-shell.md` that already has all forum / court-fee / state-specific tabular-particulars / limitation values pre-substituted. The Drafter then writes the actual content; it never has to look up forum-level or state-level data.

## Inputs

- `<case-folder>/case-facts.md` (from Reader)
- `get_pleading_base()` (`_mact_drafting_base` + `_drafting_common`)
- `get_case_type_format(<case-type>)`
- `get_state_exemplar(<state>)` (or optional `<case-folder>/case-config.md` and `<case-folder>/state-config.md` if supplied)

## Outputs

Single file saved via `save_artifact(case_folder, "format-shell.md", <content>)`: `<case-folder>/format-shell.md`

## Behaviour

1. **Resolve forum** — pull Tribunal / Court / Authority name verbatim from `case-config.md`. Use the correct nomenclature:
   - MACT (Section 166 / 164 / 161 / 147 / interim) — *"BEFORE THE MOTOR ACCIDENT CLAIMS TRIBUNAL, [District]"* (e.g. *"MOTOR ACCIDENT CLAIMS TRIBUNAL, [PLACE]"*)
   - High Court (Section 173 appeal) — *"IN THE HIGH COURT OF JUDICATURE AT [Seat], [Bench]"* (e.g. *"HIGH COURT OF JUDICATURE AT BOMBAY, [PLACE] BENCH"*)
   - Magistrate (BNSS criminal defence — rash / negligent driving) — *"BEFORE THE COURT OF THE [Judicial Magistrate First Class / Chief Judicial Magistrate / Sessions Judge], [Place]"*
   - Commissioner (EC Act 1923) — *"BEFORE THE COMMISSIONER UNDER THE EMPLOYEES' COMPENSATION ACT 1923, [Place]"*
   - Collector (Section 174) — *"BEFORE THE COLLECTOR OF THE DISTRICT, [District]"*
   - Execution Court (MACT award execution under Order 21 CPC) — *"IN THE COURT OF THE [Designation], [Place] — execution of MACT award dated ___"*
2. **Resolve case-numbering convention** — use the bench's case-number prefix (e.g. *"M.A.C.P. No. ____ of 2026"* for Maharashtra MACT; *"M.V.C. No. ____ of 2026"* for Karnataka; *"M.A.C.T. No. ____ of 2026"* / *"O.P. (M.V.) No. ____ of 2026"* per State; *"First Appeal No. ____ of 2026"* for Section 173 HC appeal; *"R.C.C. No. ____ of 2026"* for BNSS Magistrate case; *"EC Case No. ____ of 2026"* for EC Act).
3. **Resolve court-fee** — apply the correct fee schedule:
   - MACT — court fee per the State Court-Fees Act (typically a nominal slab tied to compensation claimed; some States grant total exemption for MACT petitions — see state-config)
   - HC Section 173 appeal — appeal court fee per the State Court-Fees Act
   - BNSS Magistrate — process fee per local Magistrate court schedule
   - EC Act — fee per the EC Act Rules
   - Collector recovery — nominal application fee per State revenue rules
4. **Resolve statutory opening** — load the case-type's statutory opening text from the case-type skill.
5. **Resolve State-specific Tabular Particulars schedule** — pull the State's tabular-particulars schedule from `get_state_exemplar(state)` (or `state-config.md` if provided). Where the State exemplar does not yet contain a verbatim State MV Rules schedule, fall back to the base 24-item Form 54 CMVR 1989 list in `_mact_drafting_base/SKILL.md` and note that the advocate must verify local State MV Rules before filing.
6. **Resolve limitation anchor** — write the limitation paragraph:
   - For Section 166 / 164 / 161 / 147 petitions — distinguish accident date eras carefully: (a) **on or after 1 April 2022**: Motor Vehicles (Amendment) Act, 2019 (Act 32 of 2019, s.53, w.e.f. 1-4-2022) re-inserted Section 166(3): *"No application for compensation shall be entertained unless it is made within six months of the occurrence of the accident"* (advocate to verify current Supreme Court / High Court rulings on limitation and condonation before filing); (b) **14 November 1994 to 31 March 2022**: Section 166(3) stood omitted by the 1994 Amendment, so no Section 166(3) limitation bar applied; (c) **pre-14 November 1994**: governed by the original six-month limit under erstwhile Section 166(3) (omitted in 1994).
   - For Section 173 HC appeal — 90 days from the date of award (Section 173(1) proviso — extendable on sufficient cause)
   - For Section 174 Collector recovery — within the period prescribed in the award + Section 174 statutory window
   - For EC Act 1923 claim — within two years of the accident or two years of the disease's first manifestation (Section 10 EC Act)
   - For BNSS Magistrate prosecution — limitation per BNSS Section corresponding to CrPC Sections 467 — 473 (verify current BNSS numbering)
7. **Resolve verification + affidavit nomenclature** — *"Solemnly affirmed on oath"* under the Oaths Act 1969 and Order XIX CPC, with BNS 2023 Sections 227 / 229 reference for false evidence / perjury (verify governing citations before filing — note BSA 2023 Section 1(2) excludes affidavits presented to courts/officers).
8. **Pre-substitute placeholders** into the format-shell from `case-config.md` (forum name, Member designation, claim head, multiplier-table inputs — age at death, monthly income, dependants).
9. **Hand off to Drafter** — `format-shell.md` is now ready; the Drafter writes the actual content into it.

## Anti-classification rule

The Format agent does NOT classify the case. The user / the orchestrator names the case-type via the trigger phrase (e.g. *"draft MACT 166 petition"* / *"draft hit-and-run solatium claim"* / *"draft Section 173 MV Act appeal"*). Misclassification by the user produces a wrong-shape draft — that is acceptable; classification is the user's professional call, not the plugin's.


---

## MCPB Output Persistence

After building `format-shell.md`, save it via `save_artifact(case_folder, "format-shell.md", <content>)` before proceeding to the Drafter stage (`get_agent_instructions("drafter")`). Do **not** invoke Bash or `pair_md_to_docx.sh` (not available in MCPB).

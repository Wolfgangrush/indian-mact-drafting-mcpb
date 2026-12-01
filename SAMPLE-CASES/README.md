# Sample Cases — Reviewer Examples

Three anonymised MACT fact patterns. All party names are placeholders.

## Example 1 — Section 166 fault-based compensation petition (Maharashtra)

> *"Draft a compensation petition under Section 166 MV Act 1988 before the MACT at [DISTRICT-X] (Maharashtra) for the permanent partial disability claim of [CLAIMANT] aged 32. Accident dated 2025-09-12, vehicle owned by [OWNER], driven by [DRIVER], insured with [INSURER] under policy No. [POL-N]. Claimant was a salaried IT professional earning ₹[SUM-X] per month, suffered 65% disability. Apply Sarla Verma + Pranay Sethi multiplier framework. Prayer: ₹[SUM-Y] total compensation under conventional heads."*

Tool sequence: get_agent_instructions() → create_case_folder("mact-petition-section-166-fault-based") → save_artifact(..., "inputs/source-document.txt", ...) → list_case_types → get_case_type_format("mact-petition-section-166-fault-based") → list_states → get_state_exemplar("maharashtra") → get_pleading_base → get_agent_instructions("reader") → save_artifact(..., "case-facts.md", ...) → get_agent_instructions("format") → save_artifact(..., "format-shell.md", ...) → get_agent_instructions("drafter") → save_artifact(..., "draft-v1.md", ...) → save_draft_as_docx(..., "draft-v1.docx") → get_agent_instructions("verifier") → save_artifact(..., "verification-report.md", ...) → get_agent_instructions("refiner") → save_artifact(..., "draft-v2.md", ...) → save_draft_as_docx(..., "draft-v2.docx") → get_agent_instructions("overseer") → save_artifact(..., "opposing-notes.md", ...) → save_artifact(..., "final-draft.md", ...) → save_draft_as_docx(..., "final-draft.docx")

## Example 2 — Section 164 lump-sum no-fault (Karnataka)

> *"Draft a no-fault claim under Section 164 MV Act (2019 amendment) before the MACT at Bengaluru (Karnataka) for the dependents of deceased [DECEASED], age at death 28. Accident dated 2026-01-05, fixed compensation ₹5,00,000 under Section 164. Claimants: widow [WIDOW] aged 25 and minor child aged 2. Bypass fault inquiry."*

Tool sequence: get_agent_instructions() → create_case_folder("mact-petition-section-164-lump-sum") → save_artifact(..., "inputs/source-document.txt", ...) → list_case_types → get_case_type_format("mact-petition-section-164-lump-sum") → list_states → get_state_exemplar("karnataka") → get_pleading_base → get_agent_instructions("reader") → save_artifact(..., "case-facts.md", ...) → get_agent_instructions("format") → save_artifact(..., "format-shell.md", ...) → get_agent_instructions("drafter") → save_artifact(..., "draft-v1.md", ...) → save_draft_as_docx(..., "draft-v1.docx") → get_agent_instructions("verifier") → save_artifact(..., "verification-report.md", ...) → get_agent_instructions("refiner") → save_artifact(..., "draft-v2.md", ...) → save_draft_as_docx(..., "draft-v2.docx") → get_agent_instructions("overseer") → save_artifact(..., "opposing-notes.md", ...) → save_artifact(..., "final-draft.md", ...) → save_draft_as_docx(..., "final-draft.docx")

## Example 3 — Section 173 HC appeal against MACT award (Tamil Nadu)

> *"Draft an appeal under Section 173 MV Act to the Madras High Court against the MACT, Chennai award dated 2026-02-10 in MCOP No. [MCOP-N]/2024. Grounds: inadequate quantum (MACT applied wrong multiplier age-bracket per Sarla Verma table), failure to add future-prospects 50% under Pranay Sethi, no addition for loss of consortium / love and affection / funeral expenses. Prayer: enhancement of award + interest."*

Tool sequence: get_agent_instructions() → create_case_folder("mact-appeal-section-173-to-high-court") → save_artifact(..., "inputs/source-document.txt", ...) → list_case_types → get_case_type_format("mact-appeal-section-173-to-high-court") → list_states → get_state_exemplar("tamil-nadu") → get_pleading_base → get_agent_instructions("reader") → save_artifact(..., "case-facts.md", ...) → get_agent_instructions("format") → save_artifact(..., "format-shell.md", ...) → get_agent_instructions("drafter") → save_artifact(..., "draft-v1.md", ...) → save_draft_as_docx(..., "draft-v1.docx") → get_agent_instructions("verifier") → save_artifact(..., "verification-report.md", ...) → get_agent_instructions("refiner") → save_artifact(..., "draft-v2.md", ...) → save_draft_as_docx(..., "draft-v2.docx") → get_agent_instructions("overseer") → save_artifact(..., "opposing-notes.md", ...) → save_artifact(..., "final-draft.md", ...) → save_draft_as_docx(..., "final-draft.docx")

## Notes for the reviewer

- Placeholders only (`[CLAIMANT]`, `[OWNER]`, `[DRIVER]`, `[INSURER]`, `[POL-N]`, `[SUM-X]`, `[MCOP-N]`, etc.). No real client data.
- No external API keys / accounts required.
- `save_draft_as_docx` requires `pandoc`.
- No automated pseudonymisation runs: loaded documents are sent to the AI model you use (Claude or Gemini), which sees real names, numbers, and figures. `[Placeholder]` labels in `case-facts.md` are a drafting aid, not a privacy control.

---

## Synthetic case folder for Anthropic reviewer

A fully-fictional, placeholder-only case folder is bundled at:

`SAMPLE-CASES/synthetic-mact-section-166-permanent-partial/`

It contains 3 source documents (.docx) plus a `case-facts-background.md` narrative.

**To exercise the pipeline end-to-end**, call `get_agent_instructions()` first, create a case folder via `create_case_folder("mact-petition-section-166-fault-based")`, point `read_case_folder(path)` at this sample folder, and follow every step of the orchestration script. The Reader stage will extract facts and save `case-facts.md` via `save_artifact`, Format will save `format-shell.md`, and Drafter → Verifier → Refiner → Overseer will produce `final-draft.docx` via `save_draft_as_docx`.

All identifiers in the bundled documents are fictional placeholders. Because this connector does not perform automated pseudonymisation or local re-substitution, advocates working with confidential client files should remove or mask identifiers before loading documents (for example, by using the separate `pseudonymisation-gateway` repository by hand as an optional manual step).


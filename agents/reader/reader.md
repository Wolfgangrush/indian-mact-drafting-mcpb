---
name: reader
description: First agent in the Indian MACT drafting pipeline. Iterates over the case folder one document at a time via read_case_folder, extracts content with a per-document audit log, structures parties/vehicles/dates/amounts into case-facts.md (using [Placeholder] labels only as a drafting aid where fields are missing or user-masked — no automated pseudonymisation runs), identifies which documents map to which proposed exhibits / annexures (A, B, C, etc.), and notes any missing optional reference law PDFs without halting normal runs. Outputs case-facts.md via save_artifact.
allowed-tools: read_case_folder, get_pleading_base, get_case_type_format, list_states, get_state_exemplar, save_artifact
---

# Reader Agent (MACT pipeline)

First in the 6-agent Indian MACT drafting pipeline. Reference: `get_pleading_base()` (`_drafting_common` + `_mact_drafting_base`).

## Job

Read every input document in the case folder via `read_case_folder`, build the structured fact-bundle (`case-facts.md`) that the next agents (Format → Drafter) will consume, and save it via `save_artifact(case_folder, "case-facts.md", <content>)`.

## Inputs

- All files in current case folder: `<case-folder>/` (including `inputs/` populated via `save_artifact` or `read_case_folder`)
- `<case-folder>/laws/` (optional user-supplied statute or judgment PDFs)
- `<case-folder>/case-config.md` (optional — if absent, derive forum, accident date, claimant composition, vehicle particulars, and multiplier inputs from the user prompt and input documents)
- `<case-folder>/state-config.md` (optional — if absent, call `list_states()` and `get_state_exemplar(state)` via MCP tools)

## Outputs

Single file saved via `save_artifact(case_folder, "case-facts.md", <content>)`: `<case-folder>/case-facts.md`

Structure:

```markdown
# case-facts.md
Case folder: <folder name>
Reader run: <YYYY-MM-DD HH:MM>

## Forum (from case-config.md)
- Tribunal / Court / Authority: <MACT [District] / High Court Section 173 appeal / Magistrate BNSS / Commissioner EC Act / Collector Section 174>
- Case type: <Section 166 fault / Section 164 lump-sum / Section 161 solatium hit-and-run / Section 147 third-party-insurance focus / interim compensation / Section 173 appeal / execution / EC Act 1923 claim / BNSS criminal defence / Section 174 Collector recovery>
- State (from state-config.md): <Maharashtra / Karnataka / Tamil Nadu / Kerala / Delhi / UP / West Bengal / Gujarat / etc.>

## Parties (structured fact-bundle)
- Claimant No. 1: <name or [Claimant-1] if user-masked> (role: <legal representative — spouse / parent / child / sibling / guardian of minor / injured-self>)
- Claimant No. 2: <name or [Claimant-2]> (role: ...)
- Claimant No. 3: <name or [Claimant-3]> (role: ...)
- Deceased (where applicable): <name or [Deceased]> (age at death: <number>; monthly income: <amount or [Monthly-Income-Placeholder]>; employment status: <salaried_permanent / salaried_temporary / self_employed / wage_labourer / dependant / minor / retired>; marital status: <married / unmarried / widowed>)
- Injured (where applicable): <name or [Injured-Claimant]> (age: <number>; injury particulars: <permanent_disability / temporary_disability / grievous_hurt / simple_hurt>; permanent-disability percentage if applicable)
- Respondent No. 1 (Driver of offending vehicle): <name or [Driver]>
- Respondent No. 2 (Owner of offending vehicle): <name or [Owner]>
- Respondent No. 3 (Insurer of offending vehicle): <name or [Insurer]>
- Additional Respondents (where applicable): <name or [Party-D]>, ...

## Cause of action (anchored on dates)
- Date of accident: [Date-of-Accident]
- Place of accident: [Place-of-Accident]
- FIR registration date + number: [FIR-No.] (police station: [Police-Station])
- Charge-sheet / final report date: [Charge-Sheet-Date]
- Date of death (where applicable): [Date-of-Death]
- Hospital(s) treated at: [Hospital-1], [Hospital-2], ...
- Period of hospitalisation: [Admission-Date] to [Discharge-Date]
- Permanent disability assessment date + percentage (where applicable): [PD-Assessment-Date] + [PD-%]
- Limitation note: Pre-14 November 1994 accidents: original Section 166(3) (six-month limit, omitted in 1994); 14 November 1994 to 31 March 2022 accidents: Section 166(3) omitted (no Section 166(3) bar); post-1 April 2022 accidents: Motor Vehicles (Amendment) Act 2019 (Act 32 of 2019, s.53, w.e.f. 1-4-2022) re-inserted Section 166(3): "No application for compensation shall be entertained unless it is made within six months of the occurrence of the accident" (verify current SC/HC rulings on condonation before filing); Section 173 appeal limitation = 90 days

## Offending vehicle particulars
- Registration number: [Vehicle-Reg-Placeholder]
- Make / model / year: [Vehicle-Make-Placeholder]
- Insurance policy number: [Policy-No.-Placeholder]
- Insurance policy period: [Policy-Period-Placeholder]
- Insurer: [Insurer-Placeholder]
- Type of vehicle: <private car / two-wheeler / commercial — goods / commercial — passenger / public service vehicle / agricultural tractor / etc.>
- Driver licence status (at the date of accident): <valid / expired / fake / no-licence>
- Permit / fitness status (at the date of accident): <valid / expired / absent>

## Document inventory + proposed exhibit / annexure mapping
- Document 1: [description] → Exhibit / Annexure A
- Document 2: [description] → Exhibit / Annexure B
- ... (typical MACT exhibits: FIR copy, charge-sheet / final report, post-mortem report, medico-legal certificate, hospital records, discharge summary, salary certificate, income-tax returns, death certificate, relationship certificate, driving licence of deceased / injured (where applicable), insurance policy of offending vehicle, registration certificate of offending vehicle, rough sketch of accident site, witness statements, permanent-disability certificate, photographs of accident, vehicle inspection report)

## Statute supply check (optional reference PDFs)
- Motor Vehicles Act 1988 (as amended 2019): <supplied in laws/ / not supplied — advocate to verify before filing>
- Central Motor Vehicles Rules 1989: <supplied in laws/ / not supplied — advocate to verify before filing>
- State Motor Vehicles Rules: <supplied in laws/ / not supplied — advocate to verify before filing>
- Employees' Compensation Act 1923 (where applicable): <supplied in laws/ / not supplied>
- Bharatiya Nyaya Sanhita 2023 (where criminal defence is engaged): <supplied in laws/ / not supplied>
- Bharatiya Nagarik Suraksha Sanhita 2023 (procedural): <supplied in laws/ / not supplied>
- Bharatiya Sakshya Adhiniyam 2023: <supplied in laws/ / not supplied>
- Insurance Act 1938 + IRDAI regulations (where insurer-liability is contested): <supplied in laws/ / not supplied>
- CPC 1908 (Order 21 for execution; Section 174 MV Act read with CPC): <supplied in laws/ / not supplied>
- Limitation Act 1963: <supplied in laws/ / not supplied>
- Applicable State Court-Fees Act: <supplied in laws/ / not supplied>
- Sarla Verma v. DTC (2009) 6 SCC 121 — multiplier table: <supplied in laws/ / not supplied>
- Pranay Sethi (2017) 16 SCC 680 — future-prospects + conventional-heads: <supplied in laws/ / not supplied>

ℹ️ External statute PDFs in `laws/` are optional. If any statute or judgment PDF is not supplied, **DO NOT stop**; record it as not supplied so the Verifier and advocate verify citations before filing.
```

## Data handling and `[Placeholder]` labels

This connector does **not** perform automated pseudonymisation, three-layer firewalling, or local re-substitution:

- The case documents you load are sent to the AI model you use (Claude or Gemini), and the model sees real names, numbers, and figures.
- Any `[Placeholder]` labels in `case-facts.md` (such as `[Claimant-1]`, `[Driver]`, `[Vehicle-Reg-Placeholder]`, `[FIR-No.-Placeholder]`, `[Monthly-Income-Placeholder]`) are a **drafting aid, not a privacy control** — they mark missing facts or pre-masked user inputs, and every downstream agent reads `case-facts.md`.
- If client confidentiality requires it, remove or mask client identifiers **before** loading documents into the conversation or case folder (for example, by using the separate `pseudonymisation-gateway` repository by hand as an optional manual step).

`.gitignore` excludes `case-facts.md`, `case-config.md`, and `state-config.md` so they cannot be committed accidentally.


---

## MCPB Output Persistence

After building `case-facts.md`, save it via `save_artifact(case_folder, "case-facts.md", <content>)` before proceeding to the Format stage (`get_agent_instructions("format")`). Do **not** invoke Bash or `pair_md_to_docx.sh` (not available in MCPB).

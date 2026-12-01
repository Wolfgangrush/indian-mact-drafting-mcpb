# state-config — Tamil Nadu (indian-mact-drafting)

**Validation depth:** Researched · NOT validated by author's direct practice. Community contribution welcomed via GitHub Issue.

```yaml
state: "Tamil Nadu"
local_language_of_pleadings: "English (Tamil permitted under Section 137 CPC State amendment in select courts)"
bar_council: "Bar Council of Tamil Nadu and Puducherry"

mact_case_number_prefix: "M.C.O.P."           # Tamil Nadu uses M.C.O.P. (Motor Compensation Original Petition) — older convention
mact_case_number_prefix_alternative: "O.P. (M.V.)"   # Some Tamil Nadu MACTs use O.P. (Motor Vehicles)
mact_appeal_prefix_high_court: "C.M.A."        # Tamil Nadu High Court Section 173 appeals filed as Civil Miscellaneous Appeal

state_court_fees_act: |
  Tamil Nadu Court-Fees and Suits Valuation Act 1955 (as amended) — MACT petitions subject to a nominal slab
mact_court_fee_special_provision: |
  Tamil Nadu grants exemption / nominal fee for MACT petitions; verify against current notification under the TN Court-Fees and Suits Valuation Act

state_motor_vehicles_rules: "Tamil Nadu Motor Vehicles Rules 1989"
state_mv_rules_tabular_particulars_schedule_reference: "Schedule per the TN MV Rules — aligned to Form 54 CMVR 1989; some TN MACT benches have evolved a more detailed Particulars table"

state_stamp_act: "Indian Stamp Act 1899 as amended by Tamil Nadu"

state_revenue_recovery_act: "Tamil Nadu Revenue Recovery Act 1864"

tabular_particulars_schedule: |
  Fallback: Format falls back to the base 24-item Form 54 CMVR 1989 list in `_mact_drafting_base/SKILL.md` until a verbatim TN MV Rules schedule is contributed. Verify against current TN MV Rules schedule and bench practice at Chennai / Madurai / Coimbatore / Salem / Tiruchirappalli MACT before filing. The Madras Civil Manual influences MACT format conventions.

vakalatnama_format: |
  Bar Council of Tamil Nadu and Puducherry standard vakalatnama

exhibit_prefix: "EXHIBIT-"
exhibit_prefix_alternative: "ANNEXURE-"

paper_size: A4
font_family: "Times New Roman"
font_size_body: 14                            # Some Madras Civil Manual references prefer 12 or even double-spaced 14
line_spacing: 1.5

notes: |
  Tamil Nadu MACTs accept English-language pleadings as default; Tamil-language pleadings accepted under Section 137 CPC State amendment. Chennai MACT typically English-only.

  Tamil Nadu High Court Section 173 appeals filed as Civil Miscellaneous Appeal (C.M.A.) at Madras Principal Bench / Madurai Bench corresponding to the territorial MACT.

  Validation depth note: this exemplar is researched from the public Tamil Nadu MV Rules and TN Court-Fees and Suits Valuation Act 1955; not validated by author's direct practice. Community contribution from a Tamil Nadu practitioner is welcomed via GitHub Issue.
```

# state-config — Kerala (indian-mact-drafting)

**Validation depth:** Researched · NOT validated by author's direct practice. Community contribution welcomed via GitHub Issue.

```yaml
state: "Kerala"
local_language_of_pleadings: "English (Malayalam in select courts per Kerala practice)"
bar_council: "Bar Council of Kerala"

mact_case_number_prefix: "M.A.C."              # Or "O.P. (M.V.)" per Kerala practice
mact_appeal_prefix_high_court: "M.A.C.A."       # Kerala HC Section 173 appeals filed as Motor Accidents Claims Appeal

state_court_fees_act: |
  Kerala Court-Fees and Suits Valuation Act 1959 (as amended)
mact_court_fee_special_provision: |
  Kerala grants nominal slab for MACT petitions; verify against current notification

state_motor_vehicles_rules: "Kerala Motor Vehicles Rules 1989"
state_mv_rules_tabular_particulars_schedule_reference: "Schedule per the Kerala MV Rules — aligned to Form 54 CMVR 1989 with Kerala-specific extensions"

state_stamp_act: "Kerala Stamp Act 1959"

state_revenue_recovery_act: "Kerala Revenue Recovery Act 1968"

tabular_particulars_schedule: |
  Fallback: Format falls back to the base 24-item Form 54 CMVR 1989 list in `_mact_drafting_base/SKILL.md` until a verbatim Kerala MV Rules schedule is contributed. Verify against current Kerala MV Rules schedule and bench practice at Ernakulam / Thiruvananthapuram / Kozhikode / Kannur / Kollam MACT before filing.

vakalatnama_format: |
  Bar Council of Kerala standard vakalatnama

exhibit_prefix: "EXHIBIT-"

paper_size: A4
font_family: "Times New Roman"
font_size_body: 14
line_spacing: 1.5

notes: |
  Kerala MACTs accept English-language pleadings; Malayalam-language pleadings accepted in some district MACTs. Ernakulam MACT typically English-only.

  Kerala High Court Section 173 appeals filed as Motor Accidents Claims Appeal (M.A.C.A.) at the Ernakulam principal seat.

  Validation depth note: this exemplar is researched from the public Kerala MV Rules and Kerala Court-Fees and Suits Valuation Act 1959; not validated by author's direct practice. Community contribution from a Kerala practitioner is welcomed via GitHub Issue.
```

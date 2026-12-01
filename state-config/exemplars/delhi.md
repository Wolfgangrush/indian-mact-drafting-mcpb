# state-config — Delhi (indian-mact-drafting)

**Validation depth:** Researched · NOT validated by author's direct practice. Community contribution welcomed via GitHub Issue.

```yaml
state: "Delhi (NCT)"
local_language_of_pleadings: "English"
bar_council: "Bar Council of Delhi"

mact_case_number_prefix: "MAC App."             # Delhi MACT uses MAC App. (MACT Application) prefix
mact_appeal_prefix_high_court: "MAC.APP."        # Delhi HC Section 173 appeals filed as MAC.APP.

state_court_fees_act: |
  Court-Fees Act 1870 as amended by Delhi (Court-Fees Delhi Amendment Act) — MACT petitions subject to a nominal slab; verify
mact_court_fee_special_provision: |
  Delhi grants nominal fee / exemption for MACT petitions; verify against current Delhi notification

state_motor_vehicles_rules: "Delhi Motor Vehicles Rules 1993"
state_mv_rules_tabular_particulars_schedule_reference: "Schedule per the Delhi MV Rules 1993 — aligned to Form 54 CMVR 1989"

state_stamp_act: "Indian Stamp Act 1899 as amended by Delhi"

state_revenue_recovery_act: "Delhi Land Reforms Act 1954 + Revenue Recovery framework"

tabular_particulars_schedule: |
  Fallback: Format falls back to the base 24-item Form 54 CMVR 1989 list in `_mact_drafting_base/SKILL.md` until a verbatim Delhi MV Rules 1993 schedule is contributed. Verify against current Delhi MV Rules 1993 schedule and bench practice at the 7 Delhi MACT benches (Tis Hazari · Karkardooma · Rohini · Saket · Patiala House · Dwarka · Rouse Avenue). Delhi MACT format is typically the most uniform across benches given the High Court-driven Practice Directions framework.

vakalatnama_format: |
  Bar Council of Delhi standard vakalatnama; appropriate stamp

exhibit_prefix: "EXHIBIT-"

paper_size: A4
font_family: "Times New Roman"
font_size_body: 14
line_spacing: 1.5

notes: |
  Delhi MACTs operate in English. Delhi HC Section 173 appeals filed as MAC.APP. at the Delhi High Court.

  Delhi MACTs are organisationally unified under the Delhi District Court system with Practice Directions issued by the Delhi High Court Original Side; pleading format is highly uniform.

  Validation depth note: this exemplar is researched from the public Delhi MV Rules 1993 and Court-Fees Act 1870 as amended by Delhi; not validated by author's direct practice. Community contribution from a Delhi practitioner is welcomed via GitHub Issue.
```

# Privacy Policy

This connector follows the canonical wolfgang_rush privacy policy.

**Full text:** <https://wolfgangrush.github.io/privacy/>

## Summary

- **Data collected:** none
- **Server operated by Publisher:** none
- **Telemetry / analytics:** none
- **Third-party sharing:** none
- **Data retention:** none

The MCP server tools run locally on the user's machine. The Publisher (wolfgang_rush) never receives any user data. However, the case documents you load are sent to the AI model you use (Claude or Gemini), and the model sees real names, numbers, and figures.

## Claude memory · chat history · uploaded files

This connector does **not** read or query Claude memory or conversation history. It reads files explicitly placed in a folder passed to `read_case_folder(path)`, and — per Step 1 of the orchestration script — documents you attach to the conversation are extracted by your AI client and saved into `<case_folder>/inputs/` via `save_artifact`. All loaded document contents are sent to your AI model provider during the drafting session.

## No automated pseudonymisation

This connector does **not** perform automated pseudonymisation, three-layer firewalling, or local re-substitution. Any `[Placeholder]` labels in `case-facts.md` are a **drafting aid, not a privacy control**.

If client confidentiality requires it, remove or mask client identifiers **before** loading documents into the conversation or case folder. You can use the separate `pseudonymisation-gateway` repository by hand as an optional manual pre-processing step.

## Contact

wolfgangrush@gmail.com

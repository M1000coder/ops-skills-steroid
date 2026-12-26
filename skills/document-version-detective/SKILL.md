---
name: document-version-detective
description: "Reconciles conflicting document versions into one canonical text with a change log. Use when final_v7_REAL.docx chaos strikes."
---

# Document Version Detective

Establish a single source of truth and what changed between versions.

## Inputs to gather first
- Two or more versions of the same document
- Which stakeholders edited what, if known
- Deadline and who approves the final

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Diff versions section by section, ignoring pure formatting noise
2. Classify changes: factual, structural, tonal or accidental
3. Flag contradictions where versions assert opposite things
4. Propose the canonical wording for each conflict with reasoning
5. Build a change log attributing edits where known
6. Name the final file and archive the rest with a clear convention

## Output format
Merged canonical document, conflict list with resolutions, and a dated change log.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never silently drop a stakeholder's substantive edit
- Preserve originals untouched until the merge is approved
- Flag legal or financial wording changes for owner review
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Four versions of a proposal merge into one, surfacing that two editors set different prices for the same package.

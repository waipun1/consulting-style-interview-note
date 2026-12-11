# Expert / Management Interview Notes

An AI skill for management consultants and research professionals that turns an interview transcript and rough interview notes into comprehensive, structured, evidence-grounded meeting notes.

Unlike a conventional meeting summarizer, this skill reconciles two complementary sources, preserves detailed qualitative and quantitative findings, and produces a reliable record for downstream consulting analysis.

## Use cases

| Interview type | Output |
| --- | --- |
| Expert interviews | Key insights, supporting evidence, quantitative findings, rationale and relevant examples. |
| Client management interviews | The same comprehensive interview record, plus a dedicated section for concrete client requests and agreed consulting-team follow-ups, when applicable. |

## How it works

1. Upload the AI-generated transcript from a call or meeting.
2. Upload your raw interview notes, even if they contain shorthand or incomplete sentences.
3. Ask the AI to consolidate both sources. It identifies key themes, integrates complementary information and flags material discrepancies for clarification.
4. Review the draft and respond to any clarification questions. The skill incorporates corrections and checks the final notes against both sources.

Neither source automatically takes precedence. Explicit user corrections override both sources.

## Core principles

- **Dual-source integration:** Combine information from both sources without duplication.
- **Factual accuracy:** Cross-check inconsistent names, figures, timelines and statements; ask for clarification when material uncertainty remains.
- **Completeness:** Retain relevant insights, data, rationale, examples and qualifications rather than over-summarizing.
- **Source fidelity:** Preserve attribution, numerical context and uncertainty; do not invent facts or introduce independent analysis.
- **Consulting-style writing:** Use thematic headings, conclusion-led bullets and hierarchical supporting details in natural business language.
- **Action tracking:** For management interviews, separately capture explicit client asks and agreed follow-ups, including owners and deadlines when specified.
- **Quality assurance:** Verify the final record against both inputs and user clarifications.

## Output structure

```text
Expert / Management Interview Notes
Interviewee, role, company and date (when available)

I. Key takeaways
II. Detailed interview notes
    1. Discussion topic A
    2. Discussion topic B
    ...
III. Client asks and next steps (if applicable)
IV. Outstanding clarification points (if applicable)
```

Quantitative data is embedded within the relevant discussion topics, rather than repeated in a standalone section. Conditional sections are omitted when not applicable, and the remaining sections are renumbered. The skill defaults to Markdown and the primary interview language, unless the user requests otherwise.

## Installation

Download [skill.zip](skill.zip) and upload it through the skill import option in your AI platform, if supported. Alternatively, use the files in the [skill directory](expert-management-interview-notes/) with an Agent Skills-compatible environment. The skill requires no external connectors, executable scripts or additional dependencies.

## Example prompts

**Expert interview**

> Consolidate the uploaded AI transcript and my raw expert interview notes into comprehensive interview notes. Flag any material inconsistencies for clarification.

**Management interview**

> This is a client management interview. Integrate the transcript and raw notes, and separately capture concrete client asks and agreed next steps for the consulting team, if applicable.

## Example output

Raw notes: Customer qualification 6-12 months; difficult switching.

Transcript: Standard products take about six months to qualify; complex products may take up to twelve months. Multiple rounds of testing and supplier audits create switching costs.

Consolidated note:

- **Lengthy qualification processes create customer switching barriers.** Qualification typically takes 6-12 months, depending on product complexity.
  - Standard products: approximately 6 months; complex products: up to 12 months.
  - Multiple rounds of testing and supplier audits increase switching costs.

See [additional examples](expert-management-interview-notes/references/examples.md) for discrepancy handling, preserving uncertainty and management follow-up actions.

## Repository structure

```text
README.md
skill.zip
expert-management-interview-notes/
  SKILL.md                 # Core instructions and workflow
  agents/
    openai.yaml            # Skill display metadata
  references/
    examples.md            # Four illustrative examples
```

The core instructions are intentionally compact; examples are separate and can be loaded when needed.

## Responsible use and limitations

Only upload interview material that you are authorized to process. Follow applicable confidentiality, consent and data-handling requirements. Do not commit actual client transcripts, interview notes, personal information or credentials to this repository.

AI-generated notes are a draft, not a verified verbatim record. Review the output against the source materials before relying on it for analysis or sharing it with stakeholders. The skill package has been structurally validated; performance on real interviews has not yet been independently evaluated.

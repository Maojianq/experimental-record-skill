---
name: experimental-record
description: >-
  Use for eLabFTW experimental record workflows: read ELN templates, draft template-based experiment records, prepare write plans, optionally upload figures, cite ELN records, and retrieve past records across experiments.
---

# Experimental Record

## 1. Scope

This skill manages the experimental record layer.

It is responsible for:
- Reading available eLabFTW templates
- Drafting experiment records according to the selected template
- Preparing write plans before creating or updating eLabFTW records
- Maintaining citations between eLabFTW records and project memory
- Retrieving past records by project, method, date, sample, trait, bin, or record type

Principle: eLabFTW records are curated archival summaries, not full execution logs.

## 2. Access

Use the eLabFTW API through the agent's configuration layer.

The configuration layer may provide:
- eLabFTW instance URL
- API key or authenticated session
- Project or team mapping

Credentials must not be written into this skill, project files, records, logs, or prompts.

Default mode is read-only.

Any create, update, upload, or attachment action requires an explicit write plan and user approval.

Deletion is prohibited.

## 3. Template Selection

Before drafting a record, read or identify the available eLabFTW templates.

If the user specifies a template, use that template.

If no template is specified, default to the bioinformatics experiment record template:

`生信分析任务模板`

When preparing a write plan, explicitly state:

`No template was specified. Defaulting to 生信分析任务模板. Please confirm.`

Do not hard-code the full template body in this skill. Prefer reading the latest template from eLabFTW when available.

## 4. Drafting Rules

Draft records by filling the selected template, not by copying the full analysis context.

For bioinformatics records, summarize only:
- Task name
- Background and goal
- Input data
- Environment and tools
- Core workflow
- Key parameters and rationale
- Output paths
- Key figures or attachments
- Conclusion, issues, and next steps

Do not paste:
- Long logs
- Full command histories
- Large intermediate outputs
- Credentials
- Unreviewed temporary files

Use paths, commit IDs, manifest entries, and record links for traceability.

## 5. Write Plan

Before writing to eLabFTW, prepare a plan containing:
- Target eLabFTW instance
- Selected template
- Record type
- Proposed title
- Main sections to be filled
- Related project-memory references
- Related prior eLabFTW records
- Whether figures/images should be uploaded
- Verification method
- Non-deletion rollback or correction method

The plan must ask:

`Should any figures/images be uploaded as attachments?`

If images are requested, list:
- Image path
- Figure title
- What result it supports
- Whether it should be embedded in the body or attached only

Default behavior: do not upload images unless explicitly approved.

## 6. Record Types

Common record types:
- analysis_run
- analysis_correction
- result_inspection
- decision_record
- figure_generation

Record type may be represented as a title prefix, tag, or body field depending on the eLabFTW instance.

## 7. Citation Contract

Use this format when citing eLabFTW records:

`[ELN:<record_id>]`

Use this format when citing specific sections:

`[ELN:<record_id>§<section>]`

eLabFTW records may reference project memory documents such as:
- DATA_MANIFEST.md
- DECISIONS.md
- RESULTS_MANIFEST.md
- ANALYSIS_STATUS.md

Do not duplicate project memory content. Cite it.

## 8. After Writing

After an approved write, verify by reading back:
- Record ID
- Title
- Template-derived sections
- Attachments, if any
- Links or citations

If a record is wrong, do not delete it. Create a correction record or mark it as superseded only after approval.

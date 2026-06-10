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

### 2.1 Environment Variables

Read eLabFTW credentials from environment variables:

- `ELABFTW_URL` — eLabFTW instance URL (e.g. `https://your-instance/login.php`)
- `ELABFTW_API_KEY` — API key with write permission

In Windows, the API key is stored as a User-level environment variable. Retrieve it via PowerShell:

```powershell
[System.Environment]::GetEnvironmentVariable('ELABFTW_API_KEY','User')
```

Derive the API base URL by stripping `/login.php` from `ELABFTW_URL`.

Credentials must not be written into this skill, project files, records, logs, or prompts.

### 2.2 API Usage

Construct the API endpoint from `ELAB_URL = ELABFTW_URL.replace("/login.php", "")`.

Common endpoints:
- `GET /api/v2/experiments_templates` — list available templates
- `GET /api/v2/experiments_templates/<id>` — read template body
- `GET /api/v2/experiments` — list experiments
- `GET /api/v2/experiments/<id>` — read experiment
- `POST /api/v2/experiments` — create experiment
- `PATCH /api/v2/experiments/<id>` — update experiment body

The API does not return JSON body on successful POST (status 201); this is normal.

### 2.3 Permission Model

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

### 4.1 Record Body Format

All experiment record bodies must use **HTML format**, not Markdown. eLabFTW stores and renders body content as HTML via CKEditor. Valid tags include:

- `<h1>Title</h1>` — main title
- `<h2>Section Title</h2>` — section headings
- `<p>Text content</p>` — paragraph
- `<p>&nbsp;</p>` — blank line separator
- `<strong>bold text</strong>` — emphasis
- `<input type="checkbox" checked="checked" disabled="disabled">` — completed item
- `<input type="checkbox" disabled="disabled">` — pending item
- `style="padding-left:30px;"` — indented sub-items

Use the `•` bullet character for list items inside `<p>` tags.

### 4.2 Content Rules

Draft records by filling the selected template, not by copying the full analysis context.

For bioinformatics records, summarize only:
- Task name
- Background and goal
- **Input data with absolute paths** — use full absolute Windows paths (e.g. `D:/path/expr_all_normalized.RData`)
- Environment and tools
- **Core workflow with script paths** — reference the main analysis script by its full absolute path (e.g. `D:/path/run_go_kegg_enrichment.R`)
- Key parameters and rationale
- Output paths (absolute)
- Key figures or attachments
- Conclusion, issues, and next steps

Do not paste:
- Long logs
- Full command histories
- Large intermediate outputs
- Credentials
- Unreviewed temporary files

Use commit IDs, manifest entries, and record links for traceability in addition to absolute paths.

## 5. Write Plan

Before writing to eLabFTW, prepare a plan containing:
- Target eLabFTW instance
- Selected template
- Record type
- Proposed title
- Main sections to be filled (using HTML format)
- Related project-memory references
- Related prior eLabFTW records
- Absolute paths of input data, scripts, and outputs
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

## 6. HTML Format Template

When creating experiment record body content, use this HTML structure as a template:

```html
<h1>任务名称: [analysis task name]</h1>

<h2>1. 背景与目标</h2>
<p>• [scientific question or background]</p>
<p>• [expected output]</p>

<h2>2. 输入数据</h2>
<p>• [absolute path to input file 1]</p>
<p>• [absolute path to input file 2]</p>

<h2>3. 环境与工具</h2>
<p>• [software/tool versions]</p>

<h2>4. 核心流程</h2>
<p>1. [step 1 description]</p>
<p>2. [step 2 description]</p>
<p>&nbsp;</p>
<p><strong>关键结果:</strong></p>
<p>• [key finding 1]</p>
<p>• [key finding 2]</p>

<h2>5. 输出归档</h2>
<p>• [absolute path to main script]</p>
<p>• [absolute path to output file 1]</p>

<h2>6. 结论与备注</h2>
<p><input type="checkbox" checked="checked" disabled="disabled"> [completed item]</p>
<p><input type="checkbox" disabled="disabled"> [pending item]</p>
<p>• 相关记录: [ELN:id]</p>
```

## 7. Record Types

Common record types:
- analysis_run
- analysis_correction
- result_inspection
- decision_record
- figure_generation

Record type may be represented as a title prefix, tag, or body field depending on the eLabFTW instance.

## 8. Citation Contract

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

## 9. After Writing

After an approved write, verify by reading back:
- Record ID
- Title
- Template-derived sections
- Attachments, if any
- Links or citations

If a record is wrong, do not delete it. Create a correction record or mark it as superseded only after approval.

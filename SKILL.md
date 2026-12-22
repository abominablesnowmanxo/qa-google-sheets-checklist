---
name: qa-google-sheets-checklist
description: Create Floship QA checklists in Google Sheets with a linked QA Context document for Skydive, or update existing checklists. Use when Codex needs to turn a ticket, feature description, page/tab table, regression scope, dashboard list, or QA notes into a checklist; process reviewer feedback; add screenshot evidence; renumber checks; or repair checklist formatting and dropdowns.
---

# QA Google Sheets Checklist

Use this skill to create and maintain QA checklist spreadsheets in Google Sheets for Floship.

## Chat title

When creating or updating a checklist, confirm the primary FP ticket's key and title in Paca. Use `set_thread_title` with only `title` to rename the current chat to `FP-<ticket number>. <ticket title>`. Pass the full title exactly as written in Paca, even if Codex shortens it for display. If there is no clear primary FP ticket or its title is unavailable, leave the chat title unchanged.

## Source of Truth

- Use ticket requirements, acceptance criteria and confirmed clarifications in comments or user feedback to define expected behavior. For work without a ticket, use the supplied requirements or confirmed regression scope.
- Use implementation details and automated tests as supporting evidence. Never assume a behavior is correct just because the code implements it or a test asserts it.
- Include checks for explicitly required behavior even when the implementation is missing. Do not invent behavior outside the requirements or confirmed regression scope.
- If code or tests contradict a clear requirement, keep the required outcome and flag the discrepancy in column `D`. Never mark the check `SKIPPED` while the discrepancy remains unresolved.
- If requirements are unclear or contradictory, ask for clarification. Defer only the affected expectations and continue independent checks as the active execution mode allows.

## Checklist scope

Default to a compact checklist. Select scenarios before writing rows or reviewing automated coverage.

- Cover every distinct required outcome. Include critical negative cases and directly affected regression risks when the change could break a confirmed rule, such as access control or data integrity. Keep the expected result grounded in [Source of Truth](#source-of-truth).
- Use one representative per equivalent behavior. Repeat across roles, platforms, devices, screen sizes or settings only when the expected behavior or a concrete risk differs, or the user or requirements explicitly call for separate coverage.
- Use code, automated tests and existing QA reports to check coverage. Do not turn each test, implementation detail, legacy state or migration into a checklist row.
- Expand regression only when the user explicitly requests it. Limit additional cases to the named areas. A request for full filter regression covers filters only. A request to run all existing checks keeps the existing scope.
- Preserve explicitly supplied inventories of pages, tabs or test cases. When updating a sheet, apply these rules to newly authored scenarios. Leave existing checks and evidence intact unless the requested edit calls for changes.

Before writing, ask of each proposed row, "Which requirement or concrete in-scope risk would go untested if I removed this row?" Drop rows without an answer and merge equivalent cases. Confirm all required outcomes still have coverage. Let the requirements determine the row count.

## Required Skills and Tools

Use the unified Google Drive plugin as the connector, then route each operation through the matching skill:

- **REQUIRED SUB-SKILL:** Use `google-drive:google-drive` for template copying, file and folder discovery, screenshot-folder creation, and screenshot uploads.
- **REQUIRED SUB-SKILL:** Use `google-drive:google-sheets` for spreadsheet metadata, cell reads and writes, formatting, validation, conditional formatting, rich text, row deletion, and `batchUpdate`.
- **REQUIRED FOR NEW CHECKLISTS:** Use `google-drive:google-docs` to create and verify the native QA Context document for Skydive.
- **REQUIRED SUB-SKILL:** Use `google-drive:google-drive-comments` when reviewer feedback includes Drive comments or replies.
- **CONDITIONAL SUB-SKILL:** Use `spreadsheets:Spreadsheets` only for the fallback authoring/import route described below.

Read the selected sub-skills and their required references before acting. Do not treat Drive file operations, Sheets cell operations, and Drive comments as one interchangeable tool surface.

For a new checklist:

1. Create the destination with the native-template route or its defined fallback.
2. Name the file after the ticket or requested checklist.
3. Use one worksheet named `checklist`. Reserve row 2 once for QA Context, shifting any retained content down intact. On retry, resume with the same spreadsheet and reserved row.

For a new or existing checklist:

1. Read the current worksheet structure and all source material or reviewer feedback relevant to the requested change.
2. Populate or update the checklist using the eight-column structure from the style reference.
3. Apply or preserve all formatting and dropdown rules from `references/checklist-style-guide.md`.
4. After creating the checklist, review automated test coverage and fill columns C, D and G as described below. Recheck coverage for added or materially changed rows.
5. Delete unused rows below the final checklist row when rebuilding or shortening the checklist.
6. For every new checklist, automatically create and link [QA Context for Skydive](#qa-context-for-skydive) after the coverage review, including on the import fallback. On existing checklists, preserve any context row and link during edits and rebuilds. Only add or revise context on those sheets when requested.
7. Run the content, structure, formatting, validation, and rich-text verification below.

## QA Context for Skydive

Create one native Google Doc named `<ticket key or checklist title> - QA Context`. Start with a link back to the destination checklist. Keep sharing settings unchanged.

Write a short testing brief in Russian unless the user specifies another language. Preserve exact UI labels and identifiers. Group guidance by checklist section so Skydive can use it without reading the repository.

- Explain the change, business rules and observable acceptance criteria. Link the ticket and relevant PR when available. Use requirements for expected results. Flag gaps or conflicts with code, documentation or tests instead of guessing.
- Give the staging or review app entry point, navigation, roles, settings, prerequisites and safe sample data needed to run the checks. Omit credentials, tokens and personal data.
- Highlight relevant boundaries, risks and known issues within the selected checklist scope. Summarize automated coverage and what still needs manual testing. Distinguish source review from executed tests.

Before retrying, check the existing link and any returned Doc ID. If both are missing, search Drive by title. Reuse only a document verified for this spreadsheet by its backlink or the original creation receipt. Resolve ambiguous matches or uncertain writes before creating another file.

Read back the Doc and verify its contents and checklist link. After populating and formatting the sheet, write the label and its `textFormatRuns` link to the verified Doc URL together in `B2`. If creation, linking or verification fails, preserve completed work and report the unfinished step with any verified links. Never substitute a placeholder URL.

## Style Reference

Read `references/checklist-style-guide.md` before creating or changing a checklist. Treat it as the single source of truth for visual formatting, dropdown values, conditional colors, and column dimensions.

The canonical Google Sheets template is:
https://docs.google.com/spreadsheets/d/1HovIL70ewLNtDdxxuC48fGnMq-iiFLqEP2j29V_dQjk/edit

For a new checklist, treat the canonical template as a native Google Sheets reference:

1. Use the Drive route to copy the source workbook into a new destination. Because this skill explicitly requires a single worksheet, keep only the `checklist` worksheet in the destination; duplicating that worksheet directly into a new spreadsheet is also valid when the connector supports it.
2. Before any content write, verify the destination spreadsheet ID differs from the canonical template ID. Never edit the canonical template.
3. Use the Sheets route for all metadata reads, content writes, formatting, validation, conditional-format rules, rich-text links, and row or column changes.

If the native copy route is unavailable after a grounded attempt:

1. Use `spreadsheets:Spreadsheets` to create and verify a local `.xlsx` with one `checklist` worksheet that follows the style guide.
2. Use the Drive spreadsheet-import action with `upload_mode: "native_google_sheets"`.
3. Use `google-drive:google-sheets` on the imported destination to add or repair native dropdowns, conditional formatting, rich-text links, dimensions, and final row count.

Do not create a blank Google Sheet directly while the installed `spreadsheets:Spreadsheets` capability and native import action are available. Do not repeatedly retry a failed template copy; report the original failure if the fallback is also unavailable.

When starting from a legacy checklist, preserve existing values and rich-text links while upgrading the structure:

- For a seven-column checklist, insert `Attachments` before `Area` so the existing `Area` and `TestPlanIt` columns shift to `G` and `H`.
- For a six-column checklist, insert `Attachments` before `Area`, then add the final `TestPlanIt` column.
- Confirm the finished worksheet has columns `A:H` in the canonical order below.

## Checklist Structure

Use these columns:

| Column | Header |
| --- | --- |
| A | № |
| B | Description |
| C | Status |
| D | QA Comment/Bug Description |
| E | Dev Comment |
| F | Attachments |
| G | Area |
| H | TestPlanIt |

For new checklists, leave `Dev Comment` and `Attachments` blank. Populate `Area` for every numbered check. After the automated coverage review, set `Status` and `QA Comment/Bug Description` for covered checks as described below. Leave the status blank for unexecuted manual checks and use column `D` for any coverage gaps or discrepancies.

Always include `Attachments` in column `F` and the final `TestPlanIt` column in `H`. Leave `Attachments` blank until evidence is added. When an executable check was taken from a TestPlanIt test case, populate `H` with a clickable rich-text label in the form `TestPlanIt #<case ID>` that links directly to that case. Use the TestPlanIt case URL supplied by TestPlanIt; do not show a raw URL. Leave the cell blank for checks that were not taken from TestPlanIt, and for all category rows.

Apply the Status and Area dropdowns defined in the style guide only to numbered executable check rows. Do not apply either dropdown to major section, subsection, or nested subcategory rows. If a destination inherits a Status rule that allows invalid input, repair its validation and preserve any recorded status values.

## Automated coverage review and Area

After creating a checklist, inspect the relevant automated tests on the task branch and map every numbered check to the behavior actually asserted. Read test setup, assertions and mocks; a matching name, test count, developer report or TestPlanIt case alone does not prove automated coverage.

- When automated tests cover the complete check and their assertions agree with the required outcome, set column `C` to `SKIPPED` and column `D` to the reason for skipping duplicate manual verification. Include the exact test file and test identifier, the behavior it asserts, and whether coverage was reviewed in source only or verified by execution. Example: `Manual retest skipped: covered by tests/test_labels.py::test_repeat_request_reuses_shipment, which asserts one shipment and unchanged costs. Source reviewed; not executed during checklist creation.` Use the checklist language.
- Source review can establish coverage without a new test run. Do not describe an unexecuted test as passed. If execution evidence is available, identify its commit and result; failing, disabled or skipped automated tests do not justify skipping manual verification.
- Partial coverage does not justify `SKIPPED` for the whole check. For source review alone, leave the status blank and describe the automated portion and remaining manual work in `D`. Split and renumber only if distinct required outcomes need separate verdicts. After actual execution verifies part of a check, `PARTIALLY PASSED` is allowed with a column D comment stating what passed, what remains unverified, and why. It is not a full pass and must not hide a known failure or blocker. Mocks of carrier booking, Shopify, printer output or real pack-table behavior do not prove those external outcomes.
- If tests are unavailable or coverage is unclear, leave `C` blank and state the specific coverage gap in `D`. Do not infer coverage from implementation code alone.
- Fill column `G` for every numbered check with `Frontend` for interface behavior, browser interactions, layout and operator-facing controls, or `Backend` for API contracts, validation, persistence, integrations, tasks and server-side processing. For checks spanning both, split distinct outcomes where practical; otherwise select the primary behavior being verified. Leave category rows blank.
- Preserve recorded QA results and evidence when updating an existing checklist. Do not replace a manual result or bug description with an automated-coverage note; append relevant coverage information without erasing existing content or links.

Before delivery, re-read columns `C`, `D` and `G`. Confirm every automation-based `SKIPPED` row has a concrete test reference and a reason for skipping manual verification. Verify that the cited assertions match the required outcome. Confirm every numbered row has an allowed Area value, and category rows have none. Report any unverified coverage separately from test execution results.

## Row Numbering

- Start executable-row numbering at `1`.
- Increment by `1` continuously across the entire worksheet in visible row order.
- Do not restart numbering at major sections, subsections, or nested subcategories.
- Set `A1` to `№` and `B1` to `Description`. Keep column `A` blank for all category rows.
- After inserting, deleting, moving, or rebuilding rows, renumber all executable rows before final verification. The finished sequence must contain no gaps or duplicates.

## Scenario Writing

Apply [Checklist scope](#checklist-scope) first. Write each row with concrete inputs, the action and one observable outcome. Keep prerequisites and intermediate steps in the same scenario. Split independent outcomes that need separate verdicts, such as a required UI redirect and a server-side denial.

- Choose meaningful boundaries where the expected result changes. For a midnight cutoff, cover access just before midnight and enforcement at midnight. Add finer time increments only if they change a required outcome.
- Use decision tables to identify distinct rules. In compact mode, choose one example per distinct rule. Reserve exhaustive combinations, full boundary sweeps and pairwise coverage for explicitly requested regression within its stated scope.

When the user supplies a page/tab inventory for coverage:

- Use each page as a subsection row.
- Use each tab as a check row under that page.
- For nested tabs, write the hierarchy explicitly, for example `FedEx Integration > Client View nested tab is present and opens correctly.`
- For pages with no tabs, add one page-level check such as `<Page Name> page opens correctly and displays expected data.`

For feature tickets:

- Group checks by relevant area or flow.
- Prefer concrete checks over vague wording.
- Preserve useful product terms from the source.
- Follow [Source of Truth](#source-of-truth) when defining expected results.

## List Page Checklist Flow

Before drafting list-page checks, read the [list-page guide](references/list-page-check-guide.md) within [Checklist scope](#checklist-scope). For a change to a single filter, cover its required matching behavior and any affected interactions. Leave unrelated columns, sorting and pagination out.

## Create/Edit Page Checklist Flow

Before drafting form checks, read the [create/edit guide](references/create-edit-page-check-guide.md) within [Checklist scope](#checklist-scope). Cover shared behavior once. Put Create checks before Edit checks when both modes have distinct outcomes.

## Screenshot Evidence Flow

When the user asks to add screenshots to a checklist row:

- Resolve the row, then read its `Attachments` cell in column `F` and its rich-text metadata before writing.
- Preserve all existing attachment text and links. Never replace the cell with only the new screenshot link.
- Use this canonical Drive folder for screenshot evidence:
  `https://drive.google.com/drive/u/1/folders/1W64h3HlrSJ-Xd4n7e3CSa89b1CzRGsh7`
- List the canonical folder and reuse its `<ticket> screenshots` subfolder when present. Otherwise, create that ticket subfolder directly inside the canonical folder. Use one folder per ticket, not one folder per cell.
- Upload the screenshot to the ticket subfolder. Never put a raw local path in the sheet.
- Name uploaded files with the ticket, attachment cell, and a descriptive label, for example `FP-17278 F10 validation-error.png`.
- Append each screenshot as a clickable `Screenshot` label on a new line in the `Attachments` cell:

```text
Screenshot
```

- If there are multiple screenshots, append one clickable `Screenshot` line per file.
- Use a string cell value with `textFormatRuns` so each `Screenshot` label is clickable. Do not use a `HYPERLINK` formula because it replaces the existing cell text. Do not leave naked Drive URLs in the cell.
- Preserve existing rich-text runs and cell formatting, status and area dropdowns, and checklist row structure. Only update the target `Attachments` cell content and `textFormatRuns` unless the user asks for more.
- Increase the row height only when needed to show the appended lines.
- Verify the target `Attachments` cell with rich-text metadata and list the ticket screenshot folder after writing.

After reviewer feedback:

- Read the `QA Comment/Bug Description` column with the Sheets route. Use `google-drive:google-drive-comments` to read any spreadsheet comments and replies.
- For each Drive comment that requests a row change, map it to exactly one checklist row using one or more of: a `sheet_cell_range` or explicit A1 range, an explicit worksheet row number, a check number in column `A` that resolves to one current row, or an exact quoted `Description` value.
- Read the resolved `A:H` row and confirm that its current number and description match the comment evidence before acting.
- Do not rely on Drive `anchor` metadata alone because spreadsheet comments may be unanchored or expose unsupported anchor shapes.
- If the evidence resolves to zero or multiple rows, conflicts with the current row, or identifies only the file generally, leave the sheet unchanged for that comment and report the comment ID and reason.
- Only after confirming a unique target may the agent remove or rewrite a row marked `remove check`.
- Before changing any QA Comment cell, read its `userEnteredValue`, `formattedValue`, `textFormatRuns`, and `hyperlink` metadata.
- Add requested missing checks.
- Clear a QA Comment cell only when its complete trimmed content consists solely of a processed reviewer directive, such as `remove check`, and the row remains in the sheet.
- If a reviewer directive shares a cell with QA evidence, remove only the exact directive line. Preserve all bug descriptions, legacy `Screenshot` labels, target URLs, and unrelated text.
- When changing mixed rich text, rebuild the `textFormatRuns` indexes against the updated string while preserving every remaining link and text style.
- If separating a reviewer directive from QA evidence is ambiguous, leave the cell unchanged and report it.
- Re-read every changed cell with `formattedValue`, `textFormatRuns`, and `hyperlink` metadata after writing.

After inserting, deleting, or rebuilding rows, verify formatting:

- Numbered executable rows match the body-row formatting and dropdown rules in the style guide.
- Category rows have blank number cells and match the applicable category-row formatting and dropdown rules in the style guide.
- Reapply the referenced category style only to category rows, not numbered checks.

## Formatting

Before creating or changing checklist formatting, read and apply `references/checklist-style-guide.md`. When building directly with `batchUpdate`, derive all formatting requests from that reference rather than from remembered values.

## Verification

After writing and deleting unused rows:

1. Call `get_spreadsheet_metadata` with conditional-format rules included. Confirm the workbook title, exactly one worksheet named `checklist`, its `sheetId`, `gridProperties.rowCount` equal to the final checklist row, at least eight columns, and conditional-format rules covering the executable Status cells with the values and colors defined in the style guide.
2. Read plain values from a small top range such as `A1:H5` and a small range containing the final checklist rows. Confirm the headers, first rows, and final rows.
3. Use `get_spreadsheet_cells` with `formattedValue`, `userEnteredValue`, `dataValidation`, `userEnteredFormat`, `effectiveFormat`, `textFormatRuns`, and `hyperlink` for these bounded samples:
   - the header row
   - the QA Context row when present or required
   - one row of every category type present
   - the first and last numbered executable rows
   - every populated Attachments cell, TestPlanIt cell, and every rich-text cell changed during the task
4. Compare sampled `userEnteredFormat` and `effectiveFormat` values, including borders, fills, font styling, alignment, and wrapping, against the style guide. Confirm category rows have no dropdowns and sampled executable rows have the required Status and Area dropdowns.
5. To verify numbering, automation-skip reasons, Area values and dropdown coverage for every row, read columns `A`, `C`, `D`, and `G` through the final row in bounded chunks with `formattedValue` and `dataValidation`. The nonblank values in column `A` must form the exact sequence `1` through `N` with no gaps, duplicates, or section restarts; category rows must remain blank. Every numbered row must have both dropdowns, and every category row must have neither. Confirm each Status rule uses `strict: true` with the options in the order specified in the style guide. Confirm `Attachments` cells in column `F` have neither dropdown.
6. For new checklists, confirm `A2:H2` matches the style guide and the `B2` link targets the verified QA Context Doc ID. Return both verified links on delivery. Verify each populated Attachments or TestPlanIt link from its `textFormatRuns` or `hyperlink` metadata, including the visible label and target URL.
7. To claim that formatting and borders are correct across the entire checklist, read `A1:H<final row>` in bounded chunks with `userEnteredFormat` and `effectiveFormat`. Otherwise report formatting as spot-checked against the representative rows above.
8. When available, inspect the rendered Google Sheet at normal zoom for clipping, broken wrapping, unreadable controls, and layout damage. If the user asks about keyboard selection, verify which option is highlighted immediately after pressing Enter on a blank Status cell in the Sheets editor. A populated cell can highlight its saved value.

Do not claim full verification for properties that were only spot-checked. If reads are rate-limited, report exactly which checks succeeded and which remain unverified. Do not keep retrying large ranges after quota errors.

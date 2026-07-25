---
name: qa-google-sheets-checklist
description: Create Floship QA checklists as Google Sheets using the Google Drive plugin and the saved checklist template style. Use when Codex needs to turn a ticket, feature description, page/tab table, regression scope, dashboard list, or QA notes into a Google Sheets checklist with clear test rows, status dropdowns, and Floship checklist formatting.
---

# QA Google Sheets Checklist

Use this skill to create QA checklist spreadsheets in Google Sheets for Floship.

## Required Skills and Tools

Use the unified Google Drive plugin as the connector, then route each operation through the matching skill:

- **REQUIRED SUB-SKILL:** Use `google-drive:google-drive` for template copying, file and folder discovery, screenshot-folder creation, and screenshot uploads.
- **REQUIRED SUB-SKILL:** Use `google-drive:google-sheets` for spreadsheet metadata, cell reads and writes, formatting, validation, conditional formatting, rich text, row deletion, and `batchUpdate`.
- **REQUIRED SUB-SKILL:** Use `google-drive:google-drive-comments` when reviewer feedback includes Drive comments or replies.
- **CONDITIONAL SUB-SKILL:** Use `spreadsheets:Spreadsheets` only for the fallback authoring/import route described below.

Read the selected sub-skills and their required references before acting. Do not treat Drive file operations, Sheets cell operations, and Drive comments as one interchangeable tool surface.

Preferred flow:

1. Create the destination with the native-template route or its defined fallback.
2. Name the file after the ticket or requested checklist.
3. Use one worksheet named `checklist`.
4. Populate the checklist using the seven-column structure from the style reference.
5. Apply all formatting and dropdown rules from `references/checklist-style-guide.md`.
6. Delete unused rows below the final checklist row.
7. Run the content, structure, formatting, validation, and rich-text verification below.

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

Ensure column G exists even when starting from a legacy six-column template.

## Checklist Structure

Use these columns:

| Column | Header |
| --- | --- |
| A | № |
| B | Description |
| C | Status |
| D | QA Comment/Bug Description |
| E | Dev Comment |
| F | Area |
| G | TestPlanIt |

Leave `Status`, `QA Comment/Bug Description`, `Dev Comment`, and `Area` blank for new checklists.

Always include the final `TestPlanIt` column. When an executable check was taken from a TestPlanIt test case, populate it with a clickable rich-text label in the form `TestPlanIt #<case ID>` that links directly to that case. Use the TestPlanIt case URL supplied by TestPlanIt; do not show a raw URL. Leave the cell blank for checks that were not taken from TestPlanIt, and for all category rows.

Apply the Status and Area dropdowns defined in the style guide only to numbered executable check rows. Do not apply either dropdown to major section, subsection, or nested subcategory rows.

## Row Numbering

- Start executable-row numbering at `1`.
- Increment by `1` continuously across the entire worksheet in visible row order.
- Do not restart numbering at major sections, subsections, or nested subcategories.
- Keep column `A` for the header row and all category rows blank.
- After inserting, deleting, moving, or rebuilding rows, renumber all executable rows before final verification. The finished sequence must contain no gaps or duplicates.

## Scenario Writing

Convert source material into specific, executable checklist rows.

For page/tab tables:

- Use each page as a subsection row.
- Use each tab as a check row under that page.
- For nested tabs, write the hierarchy explicitly, for example `FedEx Integration > Client View nested tab is present and opens correctly.`
- For pages with no tabs, add one page-level check such as `<Page Name> page opens correctly and displays expected data.`

For feature tickets:

- Group checks by relevant area or flow.
- Prefer concrete checks over vague wording.
- Preserve useful product terms from the source.
- Do not invent behavior that the ticket does not imply.

## List Page Checklist Flow

Before writing list-page checks, inspect the actual page implementation or API metadata. Identify visible columns, clickable fields, download fields, filters, search availability, pagination, add/create controls, empty states, and any custom renderers. Do not assume a client-side section exists when the page is admin-only.

Use a structure like:

- `<Page Name> - List Page`
- `Page access and layout`
- `Table columns and row navigation`
- `<Column name> column`
- `<Column name> column and filter`
- `Add new <record> entry point`

Avoid generic parent rows like `ADMIN SIDE` unless the checklist intentionally compares admin/client coverage.

For page access and layout:

- Add basic page-open and title checks.
- Add search presence/absence only after confirming whether the page supports search.
- Add filter icon/drawer and selected-filter summary checks when filters are available.
- Add empty-state checks when the page has a no-results state.
- Keep pagination checks here unless pagination is itself a large feature.

For pagination, make checks atomic:

- Pagination controls are present when the list has more records than one page can show.
- Pagination summary displays the current row count and total count, for example `Showing 50 rows of 527`.
- Next-page arrow loads the next page.
- Previous-page arrow returns to the previous page.
- Clicking a page number loads the selected page.
- Active filters remain applied while paging.

For table and column coverage:

- Add one check for the expected table headers and their order.
- Keep generic table checks directly under `Table columns and row navigation`, such as browser Back returning to the list and row data staying aligned after horizontal scrolling.
- Give every visible column coverage.
- Use a dedicated column subcategory when a column has multiple checks or behaviors.
- Separate title/navigation checks from generic table layout checks.

For filters:

- Add checks for filter presence, available choices, selecting one value, and clearing the filter.
- If the filter supports multiselect checkboxes, always add a separate check for selecting multiple values.

For download/file columns:

- Add separate checks that the download link is displayed when a file exists, clicking it opens or downloads the file, and the downloaded file matches the selected row.
- Add special renderer checks only when the implementation has them, for example dummy-label text instead of a PDF download link.
- Avoid `-`/empty-file placeholder checks unless explicitly requested or the empty state is important.

## Screenshot Evidence Flow

When the user asks to add screenshots to a checklist cell:

- Read the target cell and its rich-text metadata before writing.
- Preserve all existing QA text. Never replace the cell with only a screenshot link.
- Use this canonical Drive folder for screenshot evidence:
  `https://drive.google.com/drive/u/1/folders/1W64h3HlrSJ-Xd4n7e3CSa89b1CzRGsh7`
- List the canonical folder and reuse its `<ticket> screenshots` subfolder when present. Otherwise, create that ticket subfolder directly inside the canonical folder. Use one folder per ticket, not one folder per cell.
- Upload the screenshot to the ticket subfolder. Never put a raw local path in the sheet.
- Name uploaded files with the ticket, cell, and a descriptive label, for example `FP-17278 D10 validation-error.png`.
- Append each screenshot as a clickable `Screenshot` label on a new line below the existing text:

```text
Screenshot
```

- If there are multiple screenshots, append one clickable `Screenshot` line per file.
- Use a string cell value with `textFormatRuns` so each `Screenshot` label is clickable. Do not use a `HYPERLINK` formula because it replaces the existing cell text. Do not leave naked Drive URLs in the cell.
- Preserve existing rich-text runs and cell formatting, status dropdowns, and checklist row structure. Only update the target comment cell content and `textFormatRuns` unless the user asks for more.
- Increase the row height only when needed to show the appended lines.
- Verify the target cell with rich-text metadata and list the ticket screenshot folder after writing.

After reviewer feedback:

- Read the `QA Comment/Bug Description` column with the Sheets route. Use `google-drive:google-drive-comments` to read any spreadsheet comments and replies.
- For each Drive comment that requests a row change, map it to exactly one checklist row using one or more of: a `sheet_cell_range` or explicit A1 range, an explicit worksheet row number, a check number in column `A` that resolves to one current row, or an exact quoted `Description` value.
- Read the resolved `A:G` row and confirm that its current number and description match the comment evidence before acting.
- Do not rely on Drive `anchor` metadata alone because spreadsheet comments may be unanchored or expose unsupported anchor shapes.
- If the evidence resolves to zero or multiple rows, conflicts with the current row, or identifies only the file generally, leave the sheet unchanged for that comment and report the comment ID and reason.
- Only after confirming a unique target may the agent remove or rewrite a row marked `remove check`.
- Before changing any QA Comment cell, read its `userEnteredValue`, `formattedValue`, `textFormatRuns`, and `hyperlink` metadata.
- Add requested missing checks.
- Clear a QA Comment cell only when its complete trimmed content consists solely of a processed reviewer directive, such as `remove check`, and the row remains in the sheet.
- If a reviewer directive shares a cell with QA evidence, remove only the exact directive line. Preserve all bug descriptions, `Screenshot` labels, target URLs, and unrelated text.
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

1. Call `get_spreadsheet_metadata` with conditional-format rules included. Confirm the workbook title, exactly one worksheet named `checklist`, its `sheetId`, `gridProperties.rowCount` equal to the final checklist row, at least seven columns, and conditional-format rules covering the executable Status cells with the values and colors defined in the style guide.
2. Read plain values from a small top range such as `A1:G5` and a small range containing the final checklist rows. Confirm the headers, first rows, and final rows.
3. Use `get_spreadsheet_cells` with `formattedValue`, `userEnteredValue`, `dataValidation`, `userEnteredFormat`, `effectiveFormat`, `textFormatRuns`, and `hyperlink` for these bounded samples:
   - the header row
   - one row of every category type present
   - the first and last numbered executable rows
   - every populated TestPlanIt cell and every rich-text cell changed during the task
4. Compare sampled `userEnteredFormat` and `effectiveFormat` values, including borders, fills, font styling, alignment, and wrapping, against the style guide. Confirm category rows have no dropdowns and sampled executable rows have the required Status and Area dropdowns.
5. To verify numbering and dropdown coverage for every row, read columns `A`, `C`, and `F` through the final row in bounded chunks with `formattedValue` and `dataValidation`. The nonblank values in column `A` must form the exact sequence `1` through `N` with no gaps, duplicates, or section restarts; category rows must remain blank. Every numbered row must have both dropdowns, and every category row must have neither.
6. Verify each populated TestPlanIt or screenshot link from its `textFormatRuns` or `hyperlink` metadata, including the visible label and target URL.
7. To claim that formatting and borders are correct across the entire checklist, read `A1:G<final row>` in bounded chunks with `userEnteredFormat` and `effectiveFormat`. Otherwise report formatting as spot-checked against the representative rows above.
8. When available, inspect the rendered Google Sheet at normal zoom for clipping, broken wrapping, unreadable controls, and layout damage.

Do not claim full verification for properties that were only spot-checked. If reads are rate-limited, report exactly which checks succeeded and which remain unverified. Do not keep retrying large ranges after quota errors.

# Checklist Style Guide

Canonical Google Sheets template:
https://docs.google.com/spreadsheets/d/1HovIL70ewLNtDdxxuC48fGnMq-iiFLqEP2j29V_dQjk/edit

Template sheet name:
`checklist`

## Columns

Use eight columns:

When starting from a legacy seven-column template, insert `Attachments` before `Area` so the existing `Area` and `TestPlanIt` columns shift to `G` and `H`. For a legacy six-column template, insert `Attachments` before `Area`, then add the final `TestPlanIt` column.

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

Always include `Attachments` in column `F` and the final `TestPlanIt` column in `H`. Leave `Attachments` blank until evidence is added. For a check taken from TestPlanIt, add a clickable rich-text `TestPlanIt #<case ID>` label linked to the source case. Leave it blank for checks not taken from TestPlanIt and for all category rows.

## QA Context row

On new checklists, keep the headers in row 1. Use body formatting for row 2 with a bold, underlined rich-text link labeled `QA Context for Skydive` in `B2`. Leave `A2` and `C2:H2` blank. Apply no dropdowns or status colors to this row. Exclude it from numbering, section grouping and TestPlanIt imports. Start checklist content in row 3.

## Sections

Default major section labels:

- `ADMIN SIDE`
- `CLIENT SIDE`

For dashboard/page-tab checklists, use one major section such as the ticket or checklist scope, then use page names as subsection rows.

## Formatting

- Font: Arial, 10 pt throughout the used checklist range. Headers and section/category rows remain bold.
- Header row: pale yellow `#ffe599`, bold, centered, wrapped.
- Column A: pale yellow `#ffe599` down the sheet.
- Major section rows: blue `#4285f4` across columns `B:H`, bold black text with the label in column `B`.
- Subsection rows: cyan `#46bdc6` across columns `B:H`, bold label in column `B`.
- Nested subcategory rows: lighter cyan `#bcecf2` across columns `B:H`, with a bold label in column `B`. Use these rows when a subsection needs child groups, such as dashboard tabs containing graph-level checks.
- Body rows: white background.
- Apply solid black borders around every cell in the used checklist range, including blank cells.
- Description cells: left aligned, vertically middle, wrapped text.
- Status cells: centered, vertically middle, wrapped text.
- Area cells: centered, vertically middle, wrapped text.
- Comment cells: left aligned, vertically middle, wrapped text.
- Attachments cells: centered, vertically middle, wrapped text; preserve rich-text links.
- TestPlanIt cells: centered, vertically middle, wrapped text; preserve rich-text links.
- Delete all unused rows below the final checklist row so the worksheet ends at the checklist.

## Column Widths

Set column widths close to:

- A: `91px`
- B: `768px`
- C: `91px`
- D: `388px`
- E: `143px`
- F: `140px`
- G: `120px`
- H: `140px`

## Status Values

Status dropdown values in order:

- `PASSED`
- `PARTIALLY PASSED`
- `FAILED`
- `SKIPPED`

Use **Reject the input** for the Status dropdown. In Sheets API requests, set `condition.type` to `ONE_OF_LIST`, `strict` to `true`, and `showCustomUi` to `true`. Leave Status cells requiring manual verification blank and preserve existing values when repairing validation.

After creation, set `SKIPPED` for checks fully covered by verified automated test assertions and explain the reason with exact test references in column D, following SKILL.md. Leave manual checks unexecuted until testing. Apply the Status dropdown to numbered executable rows only. Do not apply it to major section, subsection, or nested subcategory rows.

Use `PARTIALLY PASSED` after execution when only part of a check is verified successfully. Column D must explain what passed, what remains unverified, and why. It is not a full pass, must not hide a known failure or blocker, and is reported separately in QA summaries. Unexecuted checks do not qualify solely because source-reviewed tests cover part of them.

Status conditional colors:

- `PASSED`: green `#00ff00`
- `PARTIALLY PASSED`: light blue `#9fc5e8`
- `FAILED`: red `#ff0000`
- `SKIPPED`: orange `#ff6d01`

Area dropdown values:

- `Frontend`
- `Backend`

Apply the Area dropdown to numbered executable rows only. Populate every numbered row with `Frontend` or `Backend` according to the primary behavior being verified, following the automated coverage review and Area rules in SKILL.md. Leave category rows blank and do not apply the Area dropdown to major section, subsection, or nested subcategory rows.

## Writing Checklist Rows

Checklist descriptions should be clear, specific, and testable.

Prefer:

- `User can select an issue type from the Type dropdown.`
- `ASN checkbox panel appears when trying to Restock an item with the Do Nothing action.`
- `QASN is grouped by SKU when the checkbox is selected.`

Avoid:

- vague rows like `Feature works correctly`
- unclear grammar like `when try to Restock item`
- inconsistent spelling such as `immediatly`, `automtically`, or `Immeditely`

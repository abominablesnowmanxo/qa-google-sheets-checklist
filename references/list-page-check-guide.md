# List-Page Checklist Guide

Use this guide when a ticket includes an admin or client list page. Inspect the implemented page and API metadata first; this is a coverage baseline, not a list of assumptions.

## Discover the Page Contract

Confirm the page route and title, visible columns and their displayed order, searchable fields, available filters and whether each is single-select, multiselect, date range, or another control. Also identify record links, downloads, custom renderers, pagination, empty states, and whether creation is allowed. Check the UI configuration and the API/admin metadata together when both exist.

## Recommended Categories

Use the page name as the subsection, then add only the applicable categories:

- `Page access and layout`
- `Table columns and row navigation`
- `<Column name> column`
- `<Column name> column and filter`
- `Add new <record> entry point`

Avoid broad parent categories such as `ADMIN SIDE` unless the checklist deliberately compares admin and client behaviour.

## Page Access and Layout

Write atomic checks for the confirmed behaviours:

- the navigation path opens the page and the title is correct;
- search is present only when the page supports it;
- filter icon and drawer are present when filters exist;
- applied-filter summary appears when filters are active;
- no-results state and its filter-recovery action work, when implemented;
- pagination controls, summary, next, previous, direct page selection, and retaining active filters while paging work, when pagination applies.

For pagination, keep each interaction separate. For example, test next, previous, direct page selection, and filter persistence as individual rows.

## Table, Columns, and Navigation

Add one check for the complete header set in displayed order. Cover every visible column. Use a dedicated column category when the column has more than one behaviour, such as navigation, a filter, a download, a timestamp format, or custom rendering.

Keep table-wide behaviours under `Table columns and row navigation`, such as returning to the list with Browser Back and maintaining row/header alignment after horizontal scrolling. Test record navigation through the actual clickable field, rather than assuming every column is clickable.

For timestamps, cover presence when applicable and the expected date/time format and timezone. For download or file columns, separately test link visibility, opening/downloading, and that the file belongs to the selected row. Add placeholder or special-renderer checks only when the implementation exposes them.

## Filters

For each confirmed filter, add checks for:

1. filter presence and available choices or controls;
2. selecting one value (or setting the applicable range) narrows results correctly;
3. clearing it restores the excluded results.

If a filter uses multiselect checkboxes, always add a separate check that selecting multiple values returns records according to the confirmed filter semantics—for example, records matching any selected value for an `__in` filter. State the expected matching behaviour explicitly. Do not combine applying and clearing a filter in one check. For date ranges, write separate From and To availability checks, then range-application and clearing checks.

## Creation and Permissions

Only test an add/create control after confirming permissions. When creation is unavailable, use a specific negative check such as `Plus (Add new) control is not displayed`; otherwise test the authorised entry point and its expected destination.

## Writing Rules

- Keep each row independently executable and observable.
- Preserve the product's actual labels, field names, and navigation path.
- Do not add checks for unimplemented search, filters, downloads, client sections, or controls.
- Keep number sequencing and row formatting in the main checklist workflow; this guide covers content scope only.

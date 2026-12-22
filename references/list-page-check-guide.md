# List-Page Checklist Guide

Use this guide when a ticket includes an admin or client list page. Start with [Source of Truth](../SKILL.md#source-of-truth). Compare the required behaviour with the page and API metadata. Keep checks for required behaviour even when it is missing.

Apply [Checklist scope](../SKILL.md#checklist-scope) to every section, including discovery and common mistakes. In compact mode, use this guide to clarify the selected scenarios. The detailed coverage and row splits below apply only to expanded regression explicitly requested for the relevant area.

## Discover the Page Contract

Confirm only the details needed for the requested coverage.

- the page route, title, navigation entry point, and access permissions;
- visible columns in displayed order, cell renderers, clickable fields, and sortable columns;
- searchable fields and matching behaviour;
- available filters and whether each is single-select, multiselect, date range, or another control;
- how search, filters, sorting, and pagination combine and persist;
- downloads, related-record links, custom renderers, placeholders, and row actions;
- pagination size, controls, summary, and boundary behaviour;
- unfiltered empty, filtered no-results, loading, and error states;
- whether creation is allowed and how permission affects the add control.

Check the route, UI configuration, API/admin metadata, permission rules, and a working sibling page when available. Use the UI to identify displayed labels and compare observed behaviour with requirements.

## Recommended Categories

Use the page name as the subsection, then add only the applicable categories:

- `Page access and layout`
- `Search and query controls`
- `Table columns and row navigation`
- `<Column name> column`
- `<Column name> column and filter`
- `Combined filters`
- `Pagination`
- `Page states`
- `Add new <record> entry point`

Avoid broad parent categories such as `ADMIN SIDE` unless the checklist deliberately compares admin and client behaviour.

## Page Access and Layout

Keep this block focused on:

- the confirmed navigation path opens the page;
- the page title is correct;
- the primary table region and applicable page-level controls are present;
- the layout has no overlap, clipping, or row/header misalignment.

Move search and filter control presence, query behaviour, pagination interactions, and page states into their applicable blocks.

## Table, Columns, and Navigation

Check the complete header set in displayed order when the header set is in scope. Cover every column in scope, including missing required columns. Use a dedicated column category when the column has more than one behaviour, such as navigation, a filter, a download, a timestamp format, or custom rendering.

Test record navigation through the actual clickable field and verify that it opens the selected row's record. Add Browser Back, horizontal scrolling, or non-clickable-column checks only when the requirements or confirmed regression scope call for them.

For each column, cover its expected value and rendering. For timestamps, cover the expected date/time format and timezone. For statuses, badges, counts, links, or placeholders, verify the expected label, colour, destination, or empty representation when in scope.

For a sortable column, keep the interactions separate:

1. the sort control is available;
2. selecting ascending sort orders the records correctly;
3. selecting descending sort orders the records correctly;
4. the active direction indicator is correct, when in scope.

Add default sort, null ordering, or sort persistence checks only after confirming those behaviours.

For a download or file column, keep these as separate checks:

1. the link or action follows its confirmed availability condition;
2. clicking it opens or downloads the file;
3. the file belongs to the selected row.

Add an absent-file placeholder check when the page should show one.

## Search and Query Controls

When search is in scope, cover separately:

1. the search control is present;
2. one result check per confirmed searchable field;
3. nonmatching records are excluded;
4. clearing the search restores the excluded records.

Confirm partial or exact matching, case sensitivity, token handling, and debounce or submit behaviour before encoding them. If search combines with filters or sorting, add a separate check for the confirmed combined semantics. Keep search-state persistence while paging separate from filter- and sort-state persistence.

## Filters

For each filter in the requested regression scope, consider these checks.

1. filter presence and available choices or controls;
2. selecting one value (or setting the applicable range) narrows results correctly;
3. clearing it restores the excluded results.

For multiselect coverage, check that selecting multiple values returns records according to the confirmed filter semantics. For example, an `__in` filter returns records matching any selected value. State the expected matching behaviour explicitly. Do not combine applying and clearing a filter in one check. For date ranges, write separate From and To availability checks, then range-application and clearing checks.

For date ranges, add From-only or To-only result checks only when single-ended ranges are supported.

When filter combinations are in scope, add a separate `Combined filters` block. Keep these checks separate:

1. the filters can be selected and remain active together;
2. the resulting records satisfy the confirmed cross-filter semantics.

Cover each query-management control in scope independently:

- applied-filter summary reflects the active filters;
- removing one summary item clears only that filter;
- Clear all removes the confirmed query state;
- search, filters, and sorting remain active across another interaction when persistence is required.

Do not assume that Clear all removes search or sorting; confirm its exact scope.

## Pagination

When pagination applies, keep each behaviour separate:

- controls appear when the result count exceeds one page;
- the summary matches the displayed row count and total count;
- the page-size limit is respected;
- Next loads the next page;
- Previous returns to the previous page;
- direct page selection loads that page;
- first- and last-page boundary states are correct, when in scope;
- active search, filters, and sorting each remain applied while paging, when persistence is required.

Do not combine Next, Previous, direct selection, and query-state persistence in one row.

## Page States

Cover the page states in scope:

- an unfiltered empty-list state;
- a filtered or searched no-results state;
- a no-results recovery action and its exact clearing behaviour;
- initial or refresh loading state;
- API-error message;
- retry action and successful recovery, when in scope.

Keep the state display and its recovery action as separate checks. Confirm whether existing table rows remain visible during refresh before writing that expectation.

## Creation and Permissions

Use the required permissions for the add/create control. When permission variants are in scope, cover them separately:

- the control is absent or disabled for a user without permission, as specified by the permission rules;
- the control is available for an authorised user;
- selecting it opens the confirmed create page.

When the rules prohibit creation for every user, use one explicit negative check such as `Plus (Add new) control is not displayed`.

## Writing Rules

- Keep each row independently executable and observable.
- Preserve the product's actual labels, field names, and navigation path.
- Use `the selected row` or `the selected record`; include fixture IDs or values only when the test setup requires them.
- Separate control presence, interaction, result correctness, clearing, persistence, and downloaded-file ownership.
- Include only behaviours supported by requirements or confirmed regression scope.
- Keep number sequencing and row formatting in the main checklist workflow; this guide covers content scope only.

## Common Mistakes

- Combining ascending and descending sorting in one check.
- Combining file opening or downloading with proof that the file belongs to the selected row.
- Testing only filter presence and one value while omitting multiselect behaviour and clearing.
- Combining simultaneous filter selection with verification of the resulting cross-filter semantics.
- Omitting combined-filter semantics or search/filter/sort persistence when the requested scope includes them.
- Treating filtered no-results, an empty dataset, loading, and API errors as the same state.
- Hard-coding example record data or assuming every column navigates to the record.
- Adding Browser Back, horizontal scrolling, retries, placeholders, or permission variants without confirmed scope.

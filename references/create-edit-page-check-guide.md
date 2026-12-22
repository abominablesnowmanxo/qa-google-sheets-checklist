# Create/Edit-Page Checklist Guide

Use this guide when a ticket includes an admin or client create page, edit page, or shared create/edit form. Start with [Source of Truth](../SKILL.md#source-of-truth). Compare the requirements for each mode with the UI and submission behaviour. Keep checks for required behaviour even when it is missing.

Apply [Checklist scope](../SKILL.md#checklist-scope) to every section, including discovery and common mistakes. In compact mode, use this guide to clarify the selected scenarios. The detailed coverage and row splits below apply only to expanded regression explicitly requested for the relevant area.

## Discover the Page Contract

Confirm only the details needed for the requested coverage.

- create and edit routes, page titles, tabs, panels, and navigation destinations;
- each field in scope, including its label, control type, required state, choices, default or stored value, and read-only conditions;
- permission and record-status rules that control page access, field editability, and action visibility;
- top actions such as download, history, and delete;
- bottom actions such as Create, Save, Close, and record-specific workflow actions;
- client-side and server-side validation, success feedback, error presentation, and post-submit navigation;
- edit-only metadata such as related-record links, dates, history, generated files, and status badges.

Inspect the route, template/component, form or serializer, API/admin metadata, permission checks, and a working sibling page when available. Treat create and edit as separate modes when their fields, defaults, actions, permissions, or outcomes differ.

## Recommended Categories

Use the page name as the subsection, then add only the applicable categories:

- `Page access and layout`
- `Form fields`
- `Read-only record information`
- `Top actions`
- `Editability and validation`
- `Bottom actions`
- `Dates and history panels`

Keep `Top actions` and `Bottom actions` as separate category blocks. Do not mix action checks into field or validation categories.

## Page Access and Layout

Cover the expected entry path and mode:

- the create or edit route opens the expected page;
- the page title and edit-mode status badge are correct;
- Back returns to the confirmed destination;
- expected tabs and panels are present without overlap or clipping;
- mode-specific content is shown only in the applicable mode.

Use generic wording such as `the selected record` or `the current record`. Include a specific record ID only when the test fixture requires it.

## Form Fields

Cover every field in scope, including missing required fields. A field check may combine presence, displayed or default value, and control type when they are observed together. Split separate behaviour into separate rows.

Add applicable checks for:

- stored values on edit and configured defaults or blank state on create;
- text, date, select, country, checkbox, textarea, file, or other controls in scope;
- select choices and persisted selection;
- multiselect fields accepting, saving, and redisplaying multiple selected values;
- date format, date control, and timezone where relevant;
- conditional fields, dependencies, and clearing behaviour;
- related-record links and their destination.

Do not use generic type-level placeholders in the finished checklist. Use the specified field labels or the confirmed field names if labels are unavailable.

## Read-Only Record Information

For edit-only metadata, verify each expected value independently:

- the displayed value belongs to the selected record;
- the value remains read-only when other fields are editable;
- links open the correct related records;
- errors, statuses, counts, and empty values appear in the expected format.

Keep this block separate from `Top actions`.

## Top Actions

For each top action in scope, cover visibility and outcome separately. Include the required permission and status variants.

For downloads, verify:

1. the action follows its confirmed availability condition, such as appearing only when a file exists;
2. clicking it opens or downloads the file;
3. the file belongs to the selected record.

For delete, verify the confirmation, cancel path, successful outcome, and permission or status rules when deletion is supported. When deletion is intentionally unavailable, use one explicit negative check such as `Delete action is not displayed`.

Apply the same structure to history or other record toolbar actions. Do not add a generic `Top actions are displayed` row when each action already has specific coverage.

## Editability and Validation

Confirm the required permissions for each record status. Separately cover:

- fields are editable in each allowed state;
- fields are read-only or the page is inaccessible in each disallowed state;
- read-only metadata remains read-only while the form is editable;
- required indicators and one check per validation rule in scope;
- invalid submission does not save;
- field-level and non-field server errors appear in the correct place;
- optional fields can be cleared and saved when blank is supported;
- entered values remain available for correction after a validation error, when required.

Do not invent direct-request, authorization-bypass, or concurrency checks unless they are part of the ticket or confirmed regression scope.

## Bottom Actions

Group Create, Save, Close, and record-specific workflow actions in one `Bottom actions` block.

For Create or Save, cover separately:

- availability for the confirmed permission and record state;
- enabled or disabled state before and after a change, when in scope;
- successful submission feedback;
- the expected redirect or page reload;
- created or saved values persist after reopening the record;
- duplicate submission prevention when required.

For Close or Cancel, verify the destination and whether unsaved changes are discarded or guarded according to the requirements.

For a workflow action such as Generate, cover:

1. availability conditions;
2. interaction with unsaved changes;
3. confirmation dialog and its expected warning and action wording;
4. cancel leaves the record unchanged;
5. confirm performs the action and shows the resulting status;
6. the expected business output is actually produced, such as a generated file becoming available;
7. failure feedback, retry, or asynchronous completion when in scope.

The action completing and its business output being produced are separate observable checks.

## Dates and History Panels

Cover dates and history when in scope. Include applicable checks for:

- Created and Modified values;
- expected date/time format and timezone;
- panel collapse and expansion when those controls are expected;
- history entry limit and ordering;
- timestamp, responsible user, and changed fields for each entry;
- empty-history message when required;
- full-history entry point when the preview is limited.

## Create/Edit Differences

Use shared checks once when both modes have the same contract. Add mode-specific rows for differences:

| Create mode | Edit mode |
| --- | --- |
| defaults or blank values | stored values |
| Create action and new-record outcome | Save action and updated-record outcome |
| create permission | change permission and status restrictions |
| no edit-only metadata unless specified | read-only metadata, top actions, dates, and history |

## Writing Rules

- Keep each row independently executable with one observable outcome.
- Preserve the product's exact labels and navigation destinations.
- Confirm conditions before writing positive or negative checks.
- Separate field coverage, validation, action availability, action execution, and resulting business output.
- Include only behaviours supported by requirements or confirmed regression scope.
- Keep numbering, formatting, dropdowns, and TestPlanIt links in the main checklist workflow; this guide covers content scope only.

## Common Mistakes

- Hard-coding the example record ID instead of referring to the selected record.
- Leaving generic field-type placeholders instead of covering each field in scope.
- Mixing toolbar, Save, Close, or workflow actions into field and validation blocks.
- Treating action confirmation as proof that its business output was produced.
- Adding browser, direct-request, permission-bypass, concurrency, or error-path checks without confirmed scope.
- Assuming create and edit modes have the same fields, permissions, actions, and metadata.

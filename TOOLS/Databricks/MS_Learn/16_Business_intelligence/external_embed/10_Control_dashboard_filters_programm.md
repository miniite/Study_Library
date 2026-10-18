---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/external_embed/10_Control_dashboard_filters_programm"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is embedding for external users? - Control dashboard filters programmatically

[← Configuration options](<09_Configuration_options.md>) · [overview ↑](<_index.md>) · section 10/10 of [What is embedding for external users?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn how to implement embedding for external users to control access and manage permissions for embedded dashboards from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In external embedding, you can read and change a dashboard's filter values from your application code. The `DatabricksDashboard` object provides methods to read the current filter state, set new values, and subscribe to filter changes. Use these methods to sync embedded filters with your own controls, set filters from application state, or update your interface when a viewer changes a filter.

The filter methods are available after the embedded dashboard's controls are ready. Databricks buffers calls made before then and applies them when the controls become available.

### Identify a filter

Each filter has an `id` of the form `<pageId>~<widgetId>` that stays the same across dashboard edits. To find the IDs for a dashboard, call `getFilters` and match on each filter's `displayName`. Use the `id` as the durable handle in your code, because `displayName` is author-controlled and can change or repeat.

A dashboard author can change a filter's ID in the dashboard editor by selecting the widget or page and using the **Update URL identifier** action.

### Read filter state

Call `getFilters` to read the current state of every filter in the dashboard. It returns an array of filter states, each with the following fields:

| Field | Description |
| --- | --- |
| `id` | The filter's URL identifier, `<pageId>~<widgetId>`. |
| `widgetType` | The filter control type: `single-select`, `multi-select`, `text`, `range`, `date-picker`, or `date-range`. |
| `displayName` | The filter's title, falling back to its field name. |
| `isDefault` | `true` when the filter shows its author-configured default value. |
| `value` | The current filter value, or `undefined` when the filter is unset or its value can't be represented. |
| `unsupportedValue` | `true` when the filter holds a value that can't be represented. Don't set values on these filters. |

```javascript
const filters = await dashboard.getFilters();
const filtersById = Object.fromEntries(filters.map((f) => [f.id, f]));
const regionFilter = filtersById['sales~region'];
```

### Set filter values

Call `setFilters` with an array of filter values to apply. Each value targets a filter by its `id` and matches the filter's type.

```javascript
await dashboard.setFilters([{ id: 'sales~region', type: 'single-select', value: 'US' }]);
```

The value fields depend on the filter type:

| Type | Value fields |
| --- | --- |
| `single-select` | `value`: a single option string. Optional `exclude: true` matches anything except the value. |
| `multi-select` | `values`: an array of option strings. Optional `exclude: true`. |
| `text` | `value`: the search text. |
| `range` | `min` and `max`: numbers. |
| `date-picker` | `value`: an ISO date or datetime string. |
| `date-range` | `min` and `max`: ISO date or datetime strings. |

To reset or clear a filter, use one of the following built-in states in place of a value:

- **Default**: `{ default: true }` resets the filter to its author-configured default. An empty string or empty array does the same.
- **All**: `{ all: true }` selects every value. On a `range` or `date-range` endpoint, it makes that end unbounded, so `min: { all: true }, max: 10` means "less than or equal to 10".
- **None**: `{ none: true }` filters everything out. Available on `single-select` and `multi-select` filters.

For dashboards in apply mode, where selections are staged until the viewer clicks **Apply**, `setFilters` commits values immediately by default. To stage values instead, pass `{ apply: false }`, then commit them later with `applyStagedFilters` or discard them with `cancelStagedFilters`.

```javascript
await dashboard.setFilters([{ id: 'sales~region', type: 'single-select', value: 'US' }], {
  apply: false,
});
await dashboard.applyStagedFilters();
```

### React to filter changes

Call `onFiltersChanged` to run a callback whenever a filter's value changes, whether from viewer interaction, an applied `setFilters` call, or a URL restore. The callback receives a snapshot of every filter's current state. It doesn't fire when you subscribe, so read the initial state with `getFilters`. `onFiltersChanged` returns a function that removes the subscription.

```javascript
const unsubscribe = dashboard.onFiltersChanged((filters) => {
  console.log('filters changed', filters);
});
// Later, to stop listening:
unsubscribe();
```

To run code after the filter controls first become available, call `onFiltersReady`. It fires once with the initial filter snapshot and returns a function that removes the subscription.

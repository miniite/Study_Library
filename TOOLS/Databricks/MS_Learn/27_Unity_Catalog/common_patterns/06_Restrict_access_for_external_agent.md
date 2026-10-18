---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/common_patterns/06_Restrict_access_for_external_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Common patterns for row filtering and column masking - Restrict access for external agents acting on behalf of a user

[← Mask a column based on attributes of the querying user](<05_Mask_a_column_based_on_attributes.md>) · [Row filtering across multiple related columns →](<07_Row_filtering_across_multiple_rela.md>) · section 6/8 of [Common patterns for row filtering and column masking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Common patterns for ABAC row filtering and column masking: type-safe masks, VARIANT for multi-type masking, fallback rules, and UDF examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Context attributes in ABAC policies are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use them, an account admin must enable the **UC ABAC Context Attributes** preview from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

Context attributes can be used to restrict data access for requests made on a user's behalf through an OAuth application ([user-to-machine (U2M) authorization](<../../23_Developers/oauth_u2m/_index.md>)). If agents are connected via OAuth, this setup can be used to prevent them from accessing data when they act on behalf of a user, even though the user can still read the data when they query it directly in the workspace.

Any OAuth-authenticated access through the Azure Databricks [CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/), the [SDKs](<../../23_Developers/sdks.md>), or the [SQL Statement Execution API](<../../23_Developers/sql_execution_tutorial/_index.md>) sets `request.is_on_behalf_of` to `'true'`, even when a user is querying manually. Access authenticated with a personal access token (PAT) does not. Genie access cannot be captured through this mechanism.

These patterns use the context attribute functions. For available attributes and behavior, see [Context attribute functions (Beta)](<../core_concepts/_index.md>).

### Connect the agent to Azure Databricks

To use context attributes, connect the agent using a [custom OAuth application](<../../12_Unity_Gateway/authentication_networking.md#connect-oauth>):

1. An account admin enables the **UC ABAC Context Attributes** preview from the account console. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
2. An account admin registers a custom OAuth application in the account console and notes its client ID.
3. Connect the agent to the Azure Databricks managed MCP through that OAuth application. See [Configure a custom OAuth client](<../../12_Unity_Gateway/authentication_networking.md#connect-oauth>).

An agent that uses the built-in `databricks-cli` client still authenticates over OAuth, so `request.is_on_behalf_of` reads `'true'`. However, you can't distinguish its requests from manual use of the CLI, because both share the `databricks-cli` client ID. To govern a specific application, register a custom OAuth application and connect the agent through it.

Warning

Make sure an agent cannot reach the data through a path your policy does not cover:

- If you restrict access based on `request.is_on_behalf_of`, make sure the agent cannot authenticate with a PAT. A PAT does not set `request.is_on_behalf_of` to `'true'`, so a condition on that attribute does not restrict it.
- If you restrict access based on `request.client_id`, make sure the agent cannot connect through a client that your condition does not cover, such as the generic `databricks-cli` client.

### Mask a column for on-behalf-of requests

Mask `ssn` for requests that run on behalf of a user, such as an agent acting through a registered OAuth application, while leaving it unmasked for direct queries:

```sql
CREATE FUNCTION hr_catalog.people.mask_ssn(s STRING) RETURNS STRING RETURN '***-**-****';

CREATE OR REPLACE POLICY mask_ssn_for_agents
ON SCHEMA hr_catalog.people
COLUMN MASK hr_catalog.people.mask_ssn
TO `account users`
FOR TABLES
WHEN has_context_attribute_value('request.is_on_behalf_of', 'true')
MATCH COLUMNS has_tag_value('pii', 'ssn') AS ssn_col
ON COLUMN ssn_col;
```

In this example, a direct query returns real values, and an on-behalf-of request sees the masked values. Using the CLI and the SQL Statement Execution API, `request.is_on_behalf_of` also reads `'true'`, so this policy masks the column for those requests too. To target a specific application instead, match `request.client_id` against that application's client ID.

### Restrict a column to an approved application

Mask `ssn` for every external request except those from your approved application, identified by its OAuth client ID:

```sql
CREATE OR REPLACE POLICY mask_ssn_unapproved_apps
ON SCHEMA hr_catalog.people
COLUMN MASK hr_catalog.people.mask_ssn
TO `account users`
FOR TABLES
WHEN NOT has_context_attribute_value('request.client_id', '<your-app-client-id>')
MATCH COLUMNS has_tag_value('pii', 'ssn') AS ssn_col
ON COLUMN ssn_col;
```

To see which application made a request, inspect the `identity_metadata.acting_resource` field in the [audit logs](<../../25_Administration/audit_logs.md>).

## Row filtering with column-only predicates

Filter rows using simple boolean logic that references only table columns. Column-only predicates enable predicate pushdown, which allows the engine to skip irrelevant data during scans (see [Understand predicate pushdown on protected tables](<../performance/_index.md>)).

```sql
CREATE FUNCTION filter_by_region(region STRING, allowed STRING)
RETURNS BOOLEAN
DETERMINISTIC
  RETURN array_contains(split(allowed, ','), lower(region));
```

Use with a policy that passes the allowed regions as a constant:

```sql
CREATE POLICY regional_access
ON CATALOG analytics
ROW FILTER filter_by_region
TO 'emea_team'
FOR TABLES
MATCH COLUMNS has_tag('region') AS rgn
USING COLUMNS (rgn, 'emea,apac');
```

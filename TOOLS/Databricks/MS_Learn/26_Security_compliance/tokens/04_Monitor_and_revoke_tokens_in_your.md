---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/tokens/04_Monitor_and_revoke_tokens_in_your"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and revoke personal access tokens - Monitor and revoke tokens in your workspace

[← Set the maximum lifetime of new personal access tokens](<03_Set_the_maximum_lifetime_of_new_pe.md>) · [Review token auto-scoping status →](<05_Review_token_auto_scoping_status.md>) · section 4/5 of [Monitor and revoke personal access tokens](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Manage access authentication for Azure Databricks REST API clients using personal access tokens (PATs).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens](https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how workspace admins can use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) to manage existing tokens in the workspace. You can also use the [Token Management API](https://docs.databricks.com/api/workspace/tokenmanagement). Databricks automatically revokes personal access tokens that haven't been used in 90 or more days.

### Get tokens for the workspace

To get the workspace's tokens:

#### Python

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

spark.createDataFrame([token.as_dict() for token in w.token_management.list()]).createOrReplaceTempView('tokens')

display(spark.sql('select * from tokens order by creation_time'))
```

#### Bash

```bash
# Filter results by a user by using the `created-by-id` (to filter by the user ID) or `created-by-username` flags.
databricks token-management list
```

### Delete (revoke) a token

To delete a token, replace TOKEN\_ID with the id of the token to delete:

```bash
databricks token-management delete TOKEN_ID
```

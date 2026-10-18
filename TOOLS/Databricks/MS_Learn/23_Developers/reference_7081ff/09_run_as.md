---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/09_run_as"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - run\_as

[← resources](<08_resources.md>) · [scripts →](<10_scripts.md>) · section 9/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The identity (`user_name` or `service_principal_name`) to use to run Declarative Automation Bundles resources. It provides the ability to separate the identity used to deploy a bundle job or pipeline from the one used to run the job or pipeline. See [Specify a run identity for a Declarative Automation Bundles workflow](<../run_as.md>).

| Key | Type | Description |
| --- | --- | --- |
| `group_name` | String | Group name of an account group assigned to the workspace. When set, all tasks run as the group and the group's permissions are used for data access. Setting this field requires being a member of the group, or having the `Assume` permission on the group. *Added in Databricks CLI version 0.283.0* |
| `service_principal_name` | String | The application ID of an active service principal. Setting this field requires the `servicePrincipal/user` role. |
| `user_name` | String | The email of an active workspace user. Non-admin users can only set this field to their own email. |

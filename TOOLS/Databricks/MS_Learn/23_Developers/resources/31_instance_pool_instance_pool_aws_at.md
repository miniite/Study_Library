---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/31_instance_pool_instance_pool_aws_at"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - instance\_pool - instance\_pool.aws\_attributes

[← instance\_pool](<30_instance_pool.md>) · [instance\_pool - instance\_pool.azure\_attributes →](<32_instance_pool_instance_pool_azure.md>) · section 31/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 31/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Attributes related to instance pools running on Amazon Web Services. If not specified at pool creation, a set of default values is used.

*Added in Databricks CLI version 1.9.0*

| Key | Type | Description |
| --- | --- | --- |
| `availability` | String | The availability type used for the spot nodes. Valid values are `SPOT` and `ON_DEMAND`. *Added in Databricks CLI version 1.9.0* |
| `instance_profile_arn` | String | (Beta) All AWS instances belonging to the instance pool have this instance profile. If omitted, instances are initially launched with the workspace's default instance profile. If defined, clusters that use the pool inherit the instance profile and must not specify their own instance profile on cluster creation or update. If the pool does not specify an instance profile, clusters using the pool can specify any instance profile. The instance profile must have previously been added to the Databricks environment by an account administrator. This feature may only be available to certain customer plans. *Added in Databricks CLI version 1.9.0* |
| `spot_bid_price_percent` | Integer | Calculates the bid price for AWS spot instances, as a percentage of the corresponding instance type's on-demand price. For example, if this field is set to `50` and the pool needs a new `r3.xlarge` spot instance, then the bid price is half the price of an on-demand `r3.xlarge` instance. If not specified, the default value is `100`. This field must be no more than `10000`. *Added in Databricks CLI version 1.9.0* |
| `zone_id` | String | Identifier for the availability zone/datacenter in which the pool resides, for example `us-west-2a`. The provided availability zone must be in the same region as the Databricks deployment. This is an optional field, and if not specified, a default zone is used. The list of available zones as well as the default value can be found by using the [List zones API](https://docs.databricks.com/api/workspace/clusters/listzones). *Added in Databricks CLI version 1.9.0* |

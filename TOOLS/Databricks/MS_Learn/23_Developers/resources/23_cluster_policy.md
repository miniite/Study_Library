---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/23_cluster_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - cluster\_policy

[← cluster - cluster.workload\_type](<22_cluster_cluster_workload_type.md>) · [dashboard →](<24_dashboard.md>) · section 23/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 23/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The cluster policy resource defines a [cluster policy](https://docs.databricks.com/api/workspace/clusterpolicies/create) that limits the ability to configure clusters based on a set of rules.

Cluster policies are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.cluster\_policies](https://databricks.github.io/cli/python/databricks.bundles.cluster_policies.html).

Note

Using Declarative Automation Bundles to define cluster policies is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 1.14.0*

```yaml
cluster_policies:
  <cluster_policy-name>:
    <cluster_policy-field-name>: <cluster_policy-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `definition` | String | Policy definition document expressed in [Databricks Cluster Policy Definition Language](https://docs.databricks.com/administration-guide/clusters/policy-definition.html). *Added in Databricks CLI version 1.14.0* |
| `description` | String | Additional human-readable description of the cluster policy. *Added in Databricks CLI version 1.14.0* |
| `libraries` | Sequence | A list of libraries to be installed on the next cluster restart that uses this policy. The maximum number of libraries is 500. See [cluster\_policy.libraries](#cluster_policy-libraries). *Added in Databricks CLI version 1.14.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.14.0* |
| `max_clusters_per_user` | Integer | Max number of clusters per user that can be active using this policy. If not present, there is no max limit. *Added in Databricks CLI version 1.14.0* |
| `name` | String | Cluster policy name requested by the user. This has to be unique. Length must be between 1 and 100 characters. *Added in Databricks CLI version 1.14.0* |
| `permissions` | Sequence | The cluster policy permissions. Cluster policies only support the `CAN_USE` permission level. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). *Added in Databricks CLI version 1.14.0* |
| `policy_family_definition_overrides` | String | Policy definition JSON document expressed in [Databricks Policy Definition Language](https://docs.databricks.com/administration-guide/clusters/policy-definition.html). The JSON document must be passed as a string and cannot be embedded in the requests. You can use this to customize the policy definition inherited from the policy family. Policy rules specified here are merged into the inherited policy definition. *Added in Databricks CLI version 1.14.0* |
| `policy_family_id` | String | ID of the policy family. The cluster policy's policy definition inherits the policy family's policy definition. Cannot be used with `definition`. Use `policy_family_definition_overrides` instead to customize the policy definition. *Added in Databricks CLI version 1.14.0* |

### cluster\_policy.libraries

**`Type: Sequence`**

A list of libraries to be installed on the next cluster restart that uses this policy. The maximum number of libraries is 500.

Each item in the list is a `Library`:

| Key | Type | Description |
| --- | --- | --- |
| `cran` | Map | Specification of a CRAN library to be installed as part of the library. *Added in Databricks CLI version 0.229.0* |
| `jar` | String | URI of the JAR library to install. Supported URIs include Workspace paths, Unity Catalog Volumes paths, and S3 URIs. For example: `{ "jar": "/Workspace/path/to/library.jar" }`, `{ "jar" : "/Volumes/path/to/library.jar" }`, or `{ "jar": "s3://my-bucket/library.jar" }`. If S3 is used, make sure the cluster has read access on the library. You may need to launch the cluster with an IAM role to access the S3 URI. *Added in Databricks CLI version 0.229.0* |
| `maven` | Map | Specification of a Maven library to be installed. For example: `{ "coordinates": "org.jsoup:jsoup:1.7.2" }`. *Added in Databricks CLI version 0.229.0* |
| `pypi` | Map | Specification of a PyPI library to be installed. For example: `{ "package": "simplejson" }`. *Added in Databricks CLI version 0.229.0* |
| `requirements` | String | URI of the requirements.txt file to install. Only Workspace paths and Unity Catalog Volumes paths are supported. For example: `{ "requirements": "/Workspace/path/to/requirements.txt" }` or `{ "requirements" : "/Volumes/path/to/requirements.txt" }`. *Added in Databricks CLI version 0.229.0* |
| `whl` | String | URI of the wheel library to install. Supported URIs include Workspace paths, Unity Catalog Volumes paths, and S3 URIs. For example: `{ "whl": "/Workspace/path/to/library.whl" }`, `{ "whl" : "/Volumes/path/to/library.whl" }`, or `{ "whl": "s3://my-bucket/library.whl" }`. If S3 is used, make sure the cluster has read access on the library. You may need to launch the cluster with an IAM role to access the S3 URI. *Added in Databricks CLI version 0.229.0* |

#### Example

The following example defines a cluster policy and grants a group permission to use it:

```yaml
# databricks.yml
bundle:
  name: cluster-policies-example
  engine: direct # Cluster policies require the direct deployment engine

resources:
  cluster_policies:
    my_policy:
      name: my-cluster-policy
      description: Standard policy for team clusters
      max_clusters_per_user: 5
      definition: |
        {
          "spark_version": {
            "type": "fixed",
            "value": "15.4.x-scala2.12"
          },
          "autotermination_minutes": {
            "type": "range",
            "maxValue": 120
          }
        }
      permissions:
        - level: CAN_USE
          group_name: data-engineers
```

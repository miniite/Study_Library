---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/54_mcp_service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - mcp\_service

[← job\_run](<53_job_run.md>) · [model\_provider\_service →](<55_model_provider_service.md>) · section 54/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 54/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The MCP service resource allows you to define [MCP services](https://docs.databricks.com/api/ai-gateway/v1/mcp-service) in a bundle. An MCP service registers an external Model Context Protocol (MCP) server through a Unity Catalog connection and exposes its tools through AI Gateway.

MCP services are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.mcp\_services](https://databricks.github.io/cli/python/databricks.bundles.mcp_services.html).

Note

Using Declarative Automation Bundles to define MCP services is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 1.17.0*

```yaml
mcp_services:
  <mcp_service-name>:
    <mcp_service-field-name>: <mcp_service-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `comment` | String | A comment or description for the MCP service. *Added in Databricks CLI version 1.17.0* |
| `config` | Map | Operational configuration for an MCP service. Groups the source reference, tool selectors, and rate limits, which configure how the MCP service behaves at invocation time. See [mcp\_service.config](#mcp_service-config). *Added in Databricks CLI version 1.17.0* |
| `grants` | Sequence | The grants associated with the MCP service. See [grant](#grants). *Added in Databricks CLI version 1.17.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.17.0* |
| `mcp_service_id` | String | Required. The ID to use for the MCP service. This becomes the final component of the service's resource name. *Added in Databricks CLI version 1.17.0* |
| `parent` | String | Required. The Unity Catalog schema in which to create the MCP service, in the format `schemas/{catalog}.{schema}`. *Added in Databricks CLI version 1.17.0* |

### mcp\_service.config

**`Type: Map`**

Operational configuration for an MCP service. Groups the source reference, tool selectors, and rate limits, which configure how the MCP service behaves at invocation time.

*Added in Databricks CLI version 1.17.0*

| Key | Type | Description |
| --- | --- | --- |
| `include_tool_selectors` | Sequence | Tool names or prefix patterns to expose from the MCP server. Use exact tool names or prefix patterns such as `read_*`. An empty list exposes all tools. At most 1,024 selectors are allowed, and each selector can contain at most 256 characters. *Added in Databricks CLI version 1.17.0* |
| `rate_limits` | Sequence | Rate limits for tool invocations. Supported scopes are user, group, service principal, the service as a whole, and each user by default. Request and token limits are supported. Empty when no rate limit is configured. *Added in Databricks CLI version 1.17.0* |
| `source_connection` | Map | Unity Catalog connection referencing the MCP server. Required on create. *Added in Databricks CLI version 1.17.0* |

#### Example

```yaml
resources:
  mcp_services:
    my_mcp:
      parent: schemas/main.default
      mcp_service_id: test_mcp_1
      comment: 'Points at a Unity Catalog connection hosting an MCP server'
      config:
        source_connection:
          name: connections/main.default.mcp_conn_1
```

## model (legacy)

**`Type: Map`**

The model resource allows you to define [legacy models](https://docs.databricks.com/api/workspace/modelregistry/createmodel) in bundles. Databricks recommends you use Unity Catalog [registered models](#registered_models) instead.

---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/http/06_Secure_your_network_connectivity_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/http"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to external HTTP services - Secure your network connectivity to external services

[← Send an HTTP request using `http_request`](<05_Send_an_HTTP_request_using_http_re.md>) · [overview ↑](<_index.md>) · section 6/6 of [Connect to external HTTP services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to create a Unity Catalog connection to an external HTTP service and send authenticated requests from Azure Databricks using the HTTP connection proxy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/http](https://learn.microsoft.com/en-us/azure/databricks/query-federation/http); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks routes traffic for HTTP connections through your workspace's serverless compute plane to external services. You can secure this traffic using Private Link or IP allowlisting.

### Private Link (recommended)

Private Link provides complete tenant isolation. Only your Azure Databricks workspace can reach your service through the connection. Traffic travels over a private connection rather than the public internet. Use Private Link for external services hosted inside your cloud network (VPC or VNet).

To configure Private Link, see [Configure private connectivity to resources in your VNet](<../../26_Security_compliance/pl_to_internal_network.md>). For proxy setup patterns, see the [Private and Dedicated Connectivity Patterns for Azure Databricks Serverless blog series](https://community.databricks.com/t5/technical-blog/private-and-dedicated-connectivity-patterns-for-databricks/ba-p/91134).

### IP allowlisting

If Private Link is not an option, configure your external service's firewall rules to allowlist Azure Databricks serverless outbound IPs. With IP allowlisting, outbound IPs are shared across Azure Databricks customers, so this approach does not provide tenant isolation.

For the serverless outbound IPs and instructions on how to allowlist them, see [Configure a firewall for serverless compute access](<../../26_Security_compliance/serverless_firewall_config/_index.md>).

Note

Using HTTP connections may incur Azure Databricks data transfer charges. For more information, see [Data transfer and connectivity pricing](https://www.databricks.com/product/pricing/data-transfer-connectivity).

## Limitations

- The `http_request` function is rate limited. It is designed for interactive and agent-based use cases, not for high-volume batch queries. If you run `http_request` across many rows in a single query, requests might be throttled and result in errors. To work around this, use the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>) to send requests in smaller batches with delays between them. For new code, Databricks recommends using the [Unity Catalog connections proxy endpoint](#proxy) with the provider's SDK instead of `http_request`.

## Additional resources

- Register [External MCP servers](<../../12_Unity_Gateway/register_mcp_service.md>) to connect agents to external MCP servers.

- [Secure your network connectivity to external services](#secure-network-connectivity) with Private Link or IP allowlisting.

---
id: "TOOLS/Databricks/MS_Learn/23_Developers/properties/02_Connection_and_proxy_properties"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported connection properties - Connection and proxy properties

[← Authentication properties](<01_Authentication_properties.md>) · [SSL trust store configuration properties →](<03_SSL_trust_store_configuration_prop.md>) · section 2/8 of [Supported connection properties](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Discover the connection properties supported by the Databricks JDBC Driver, version 3 and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following connection and proxy properties are supported by the [Databricks JDBC Driver](<../jdbc_oss.md>). Properties are case insensitive.

| Property | Default value | Description |
| --- | --- | --- |
| `AsyncExecPollInterval` | `200` | The time in milliseconds between each poll for the asynchronous query execution status. Asynchronous refers to the fact that the RPC call used to execute a query against Spark is asynchronous. It does not mean that JDBC asynchronous operations are supported. |
| `CFProxyAuth` | `0` | If set to `1`, the driver uses the proxy authentication user and password, represented by `CFProxyUID` and `CFProxyPwd`. |
| `CFProxyHost` | `null` | A string that represents the name of the proxy host to use when `UseCFProxy` is also set to `1`. |
| `CFProxyPort` | `null` | An integer that represents the number of the proxy port to use when `UseCFProxy` is also set to `1`. |
| `CFProxyPwd` | `null` | A string that represents the password to use for proxy authentication when `CFProxyAuth` and `UseCFProxy` are also set to `1`. |
| `CFProxyUID` | `null` | A string that represents the username to use for proxy authentication when `CFProxyAuth` and `UseCFProxy` are also set to `1`. |
| `ConnCatalog` or `catalog` | `SPARK` | The name of the default catalog to use. |
| `ConnSchema` or `schema` | `default` | The name of the default schema to use. This can be specified either by replacing `<schema>` in the URL with the name of the schema to use or by setting the `ConnSchema` property to the name of the schema to use. |
| `ProxyAuth` | `0` | If set to `1`, the driver uses the proxy authentication user and password, represented by `ProxyUID` and `ProxyPwd`. |
| `ProxyHost` | `null` | A string that represents the name of the proxy host to use when `UseProxy` is also set to `1`. |
| `ProxyPort` | `null` | An integer that represents the number of the proxy port to use when `UseProxy` is also set to `1`. |
| `ProxyIgnoreList` | `""` (empty string) | A comma-separated list of hosts or domains that bypass the proxy when `UseProxy` is set to `1`. For example: `localhost,127.0.0.1`. |
| `ProxyPwd` | `null` | A string that represents the password to use for proxy authentication when `ProxyAuth` and `UseProxy` are also set to `1`. |
| `ProxyUID` | `null` | A string that represents the username to use for proxy authentication when `ProxyAuth` and `UseProxy` are also set to `1`. |
| `UseCFProxy` | `0` | If set to `1`, the driver uses the cloud fetch proxy settings if they are provided, otherwise use the regular proxy. |
| `UseProxy` | `0` | If set to `1`, the driver uses the provided proxy settings (for example: `ProxyAuth`, `ProxyHost`, `ProxyPort`, `ProxyPwd`, and `ProxyUID`). |
| `UseSystemProxy` | `0` | If set to `1`, the driver uses the proxy settings that have been set at the system level. If any additional proxy properties are set in the connection URL, these additional proxy properties override those that have been set at the system level. |

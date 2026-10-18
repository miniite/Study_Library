---
id: "TOOLS/Databricks/MS_Learn/23_Developers/properties/08_Other_feature_properties"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported connection properties - Other feature properties

[← Logging properties](<07_Logging_properties.md>) · [overview ↑](<_index.md>) · section 8/8 of [Supported connection properties](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Discover the connection properties supported by the Databricks JDBC Driver, version 3 and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following properties enable features in the [Databricks JDBC Driver](<../jdbc_oss.md>). Properties are case insensitive.

| Property | Default value | Description |
| --- | --- | --- |
| `EnableArrow` | `1` | Enables Apache Arrow serialization for result set transfers. Cloud Fetch relies on Arrow, so disabling Arrow also disables Cloud Fetch. Set to `0` to disable. Version 3.3.1 and above supports Arrow with JDK 16 and above. Version 3.2.1 and below with JDK 16 and above might produce runtime errors. To work around this, restart your application or driver with the JVM option `--add-opens=java.base/java.nio=org.apache.arrow.memory.core,ALL-UNNAMED`. Arrow and Cloud Fetch aren't supported on IBM AIX. |
| `EnableComplexDatatypeSupport` | `0` | If set to `1`, support for complex data types (ARRAYs, STRUCTs, MAPs) as native Java objects instead of strings is enabled. |
| `EnableDirectResults` | `1` | If set to `1`, enables direct results for improved query performance. |
| `EnableGeoSpatialSupport` | `0` | If set to `1`, enables support for geospatial data types (GEOMETRY and GEOGRAPHY) as structured Java objects. Requires `EnableComplexDatatypeSupport=1` and `EnableArrow=1` (Arrow is enabled by default). When disabled, geospatial columns are returned as STRING in EWKT format. See [ST geospatial functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-st-geospatial-functions). |
| `EnableSqlScripting` | `1` or `true` | Enables SQL scripting support for compound statement blocks (BEGIN...END) and stored procedure calls. Available in driver version 1.0.10 and above with Databricks Runtime 16.3 and above. Stored procedures require Databricks Runtime 17.0 and above and driver version 3.0.1 and above. Use `Statement` or `PreparedStatement` to call procedures. `CallableStatement` isn't supported. For syntax and examples, see [SQL scripting](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-scripting). |
| `EnableMetricViewMetadata` | `0` | If set to `1`, enables enhanced metadata operations for metric views. See [Work with metric view metadata using the Databricks JDBC Driver](<../metadata.md>). |
| `EnableTelemetry` | `0` | If set to `1`, telemetry is enabled. See [Telemetry](#telemetry). |
| `EnableVolumeOperations` | `1`or `true` | The client info property to enable volume operations on a stream. See [Manage files in volumes with the Databricks JDBC Driver](<../volumes_0a4098.md>). By default, this property also enables the REMOVE operation on a volume. **Important:** You must set this as a client info property. Providing it only in the connection URL does not enable volume operations for a stream. |
| `MaxBatchSize` | `500` | The maximum batch size for batch operations and data processing. |
| `QueryResultCompressionType` | 1 | Valid values are 0 (for no compression), and 1 (for LZ4 compression). The driver automatically overrides to 0 (no compression) for inline results regardless of the configured setting |
| `UserAgentEntry` | `browser` | The User-Agent entry to be included in the HTTP request. This value is in the following format: `[ProductName]/[ProductVersion] [Comment]` |
| `UseThriftClient` | `1` | Whether the JDBC driver should use the Thrift client or [Statement Execution APIs](https://docs.databricks.com/api/statement-execution/v1/statement-execution). |
| `VolumeOperationAllowedLocalPaths` | `` | The comma separated list of allowed local paths for downloading and uploading of Unity Catalog volume ingestion files. The paths include sub-directories as well. When not specified, this falls back to the value of `StagingAllowedLocalPaths`, then to an empty string which specifies no restrictions. See [Manage files using volumes](<../volumes_0a4098.md>). **Important:** If the setup is in a multi-tenant environment (such as BI tools or developer services), and the users control the full JDBC URL, the service should set this property to a sandbox location or a non-existent path. This prevents users from writing arbitraty files and interferring with the service's internal deployment. |

### Telemetry collection

Telemetry enables Databricks to streamline debugging and provide timely troubleshooting by collecting:

- Client environment details (driver version, runtime, OS details)
- JDBC connection configurations (excludes any PII data)
- Operation latency measurements
- Execution result format (inline JSON, Arrow, etc.)
- Operation types (execution query, metadata query, volume operations)
- Error classification data
- Retry counts

Note

Databricks maintains strict privacy standards ensuring no collection of query content, results, or personally identifiable information (PII).

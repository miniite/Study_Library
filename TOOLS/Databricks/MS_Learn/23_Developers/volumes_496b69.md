---
id: "TOOLS/Databricks/MS_Learn/23_Developers/volumes_496b69"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage files in Unity Catalog volumes with the Databricks JDBC Driver (Simba)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/volumes)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to upload, download, and delete files in Unity Catalog volumes using the Databricks JDBC Driver (Simba).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/volumes](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page applies to the Simba JDBC Driver (Legacy), versions below version 3. Databricks strongly recommends migrating to the [Databricks JDBC Driver](<jdbc_oss.md>) for JDBC connectivity. It includes improvements such as support for Unity Catalog metric views, transactions that span multiple SQL statements, stored procedures, faster large-result retrieval, and built-in client telemetry.

This page describes how to upload, download, and delete files in Unity Catalog [volumes](<../06_Data_guides/volumes/_index.md>) using the [Databricks JDBC Driver](<jdbc.md>).

## Requirements

- Databricks JDBC Driver version 2.6.38 or above
- Native query mode enabled (default). If disabled, add `UseNativeQuery=1` or `UseNativeQuery=2` to your connection string.

For a complete Java example with authentication setup, see [Authentication settings for the Databricks JDBC Driver (Simba)](<authentication_0641b1/_index.md>).

## Upload a file

To upload a file, add the `StagingAllowedLocalPaths` property to your connection string with the path of the file to upload. For multiple source locations, use a comma-separated list (for example, `/tmp/,/usr/tmp/`).

Important

In multi-tenant environments where users control the JDBC URL (such as BI tools or developer services), set `StagingAllowedLocalPaths` to a sandbox location or non-existent path. This prevents users from writing arbitrary files and interfering with the service's internal deployment.

To overwrite an existing file, add `OVERWRITE` to the statement.

```java
// ...
p.put("StagingAllowedLocalPaths", "/tmp/");

Connection conn = DriverManager.getConnection(url, p);
Statement stmt = conn.createStatement();

stmt.executeQuery("PUT '" +
                  "/tmp/my-data.csv" +
                  "' INTO '" +
                  "/Volumes/main/default/my-volume/my-data.csv" +
                  "' OVERWRITE")
// ...
```

## Download a file

Use `GET` to download a file from a volume to a local path:

```java
// ...
Connection conn = DriverManager.getConnection(url, p);
Statement stmt = conn.createStatement();

stmt.executeQuery("GET '" +
                  "/Volumes/main/default/my-volume/my-data.csv" +
                  "' TO '" +
                  "/tmp/my-downloaded-data.csv" +
                  "'")
// ...
```

## Delete a file

Use `REMOVE` to delete a file from a volume:

```java
// ...
Connection conn = DriverManager.getConnection(url, p);
Statement stmt = conn.createStatement();

stmt.executeQuery("REMOVE '" +
                  "/Volumes/main/default/my-volume/my-data.csv" +
                  "'")
// ...
```

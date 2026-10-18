---
id: "TOOLS/Databricks/MS_Learn/23_Developers/volumes_0a4098"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage files in volumes with the Databricks JDBC Driver

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/volumes)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to upload, download, and delete files in Unity Catalog volumes using the Databricks JDBC Driver, version 3 and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/volumes](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks offers bulk ingestion capabilities using Unity Catalog volumes, which allows users to transfer datasets to and from local files like CSV files. See [What are Unity Catalog volumes?](<../06_Data_guides/volumes/_index.md>).

This article describes how to manage files in volumes, as well as read and write streams to and from volumes, using the [Databricks JDBC Driver, version 3 and above](<jdbc_oss.md>).

## Enable volume operations

To enable Unity Catalog volume operations, set the connection property `VolumeOperationAllowedLocalPaths` to a comma separated list of allowed local paths for the volume operations. See  [Other feature properties](<properties/_index.md>)

Unity Catalog must be enabled to use this feature. Similar functionality is available using the Databricks UI. See [Work with files in Unity Catalog volumes](<../06_Data_guides/volume_files/_index.md>).

The Unity Catalog ingestion commands are SQL statements. The examples below demonstrate PUT, GET, and REMOVE operations.

### Upload a local file

To upload a local file `/tmp/test.csv` into a Unity Catalog volume path as `/Volumes/main/default/e2etests/file1.csv`, use the PUT operation:

```text
  PUT '/tmp/test.csv' INTO '/Volumes/main/default/e2etests/file1.csv' OVERWRITE
```

### Download a file

To download a file from the Unity Catalog volume path `/Volumes/main/default/e2etests/file1.csv` into a local file `/tmp/test.csv`, use the GET operation:

```text
  GET '/Volumes/main/default/e2etests/file1.csv' TO '/tmp/test.csv'
```

### Delete a file

To delete a file with a Unity Catalog volume path `/Volumes/main/default/e2etests/file1.csv`, use the REMOVE operation:

```text
  REMOVE '/Volumes/main/default/e2etests/file1.csv'
```

## Read/write data using a stream

The JDBC driver supports streaming to read and write data from and to Unity Catalog volumes by providing the interface `IDatabricksVolumeClient`. See [IDatabricksVolumeClient reference](<reference.md#IDatabricksVolumeClient>) for available APIs.

The `IDatabricksVolumeClient` can be initialized using the `DatabricksVolumeClientFactory` factory utility:

```java
import com.databricks.jdbc.api.impl.volume.DatabricksVolumeClientFactory;
import com.databricks.jdbc.api.volume.IDatabricksVolumeClient;

IDatabricksVolumeClient volumeClient = DatabricksVolumeClientFactory.getVolumeClient(Connection conn);
```

### Write a file into a volume from a stream

```java
// Create the connection and enable the volume operations.
Connection connection = DriverManager.getConnection(url, prop);
connection.setClientInfo("enableVolumeOperations", "1");
File file = new File("/tmp/test.csv");
FileInputStream fileInputStream = new FileInputStream(file);

// Upload the file stream to UC Volume path
IDatabricksVolumeClient volumeClient = DatabricksVolumeClientFactory.getVolumeClient(Connection conn);
volumeClient.putObject(catalog, schema, volume, objectPath, inputStream, contentLength, true /* overwrite */);
```

### Read a volume file as a stream

```java
import org.apache.http.entity.InputStreamEntity;

// Create the connection and enable the volume operations.
Connection connection = DriverManager.getConnection(url, prop);
connection.setClientInfo("enableVolumeOperations", "1");
File file = new File("/tmp/test.csv");
FileInputStream fileInputStream = new FileInputStream(file);

// Upload the file stream to UC Volume path
IDatabricksVolumeClient volumeClient = DatabricksVolumeClientFactory.getVolumeClient(Connection conn);
InputStreamEntity volumeDataStream = volumeClient.getObject(catalog, schema, volume, objectPath);
```

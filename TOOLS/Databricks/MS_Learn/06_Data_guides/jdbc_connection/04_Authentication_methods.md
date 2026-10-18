---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection/04_Authentication_methods"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JDBC connection - Authentication methods

[← Requirements](<03_Requirements.md>) · [Step 2: Create a JDBC connection →](<05_Step_2_Create_a_JDBC_connection.md>) · section 4/10 of [JDBC connection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn how to connect to external databases using JDBC with Unity Catalog connections, including driver installation, query options, and migration guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Static Credential

Static credential authentication stores credentials directly on the connection — for example, a username and password, an API key, or any other credential field accepted by the target JDBC driver. The credentials are passed through to the JDBC driver as-is when the connection is used.

OAuth Machine-to-Machine

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

OAuth Machine-to-Machine (M2M) authentication is used when two systems or applications communicate without direct user involvement. Tokens are issued to a registered machine client, that uses its own credentials to authenticate. This authentication method is ideal for service-to-service communication, microservices, and automation tasks in which no user context is needed.

When the JDBC connection uses OAuth M2M, Unity Catalog exchanges the client credentials at the configured token endpoint and passes only the resulting short-lived access token to the JDBC driver using the driver's token parameter.

## Step 1: Create a volume and install the JDBC JAR

The JDBC connection reads and installs the JDBC driver JAR from a Unity Catalog volume.

1. If you don't have write and read access to an existing volume, [create a new volume](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-volume):

   ```sql
   CREATE VOLUME IF NOT EXISTS my_catalog.my_schema.my_volume_JARs
   ```
2. [Upload the JDBC driver JAR](<../volume_files/_index.md>) to the volume.
3. Grant read access on the volume to the users who query the connection:

   ```sql
   GRANT READ VOLUME ON VOLUME my_catalog.my_schema.my_volume_JARs TO `account users`
   ```

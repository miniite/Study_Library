---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection/05_Step_2_Create_a_JDBC_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JDBC connection - Step 2: Create a JDBC connection

[← Authentication methods](<04_Authentication_methods.md>) · [Step 3: Grant the `USE` privilege →](<06_Step_3_Grant_the_USE_privilege.md>) · section 5/10 of [JDBC connection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn how to connect to external databases using JDBC with Unity Catalog connections, including driver installation, query options, and migration guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A JDBC connection is a securable object in Unity Catalog. It specifies the JDBC driver, the URL path, credentials for accessing an external database system, and allowlisted options that the querying user can specify. To create a connection, use Catalog Explorer or the `CREATE CONNECTION` SQL command in a Azure Databricks notebook or the Databricks SQL query editor. See [Authentication methods](#authentication-methods) for the supported authentication methods.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

Before you create a connection, note the following:

- The metastore admin or user creating the connection must have the `CREATE CONNECTION` privilege.
- The URL and credentials are the only required options. Don't embed credentials in the URL, because logs or errors can expose them. Use the dedicated credential options for your chosen [authentication method](#authentication-methods).
- Use `externalOptionsAllowList` to control which Spark data source options users can specify at query time. If not specified, the default is `'dbtable,query,partitionColumn,lowerBound,upperBound,numPartitions'`. Set it to an empty string to restrict users to only the options defined in the connection. Users can never specify `url` or `host`.
- If your target database requires selecting a database at query time (for example, SQL Server, where the database isn't pinned by the connection URL), include `database` in `externalOptionsAllowList` so that querying users can pass it. `database` is not in the default allowlist.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click ![Plug icon.](<../../_media/plugicon_2bad2d_2dd789.svg>) **Connect**, then click **Connections**.
3. Click **Create connection**.
4. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
5. For **Connection type**, select **JDBC**.
6. (Optional) Add a comment.
7. Click **Next**.
8. On the **Connection details** page, enter the following connection properties:

   | Property | Description |
   | --- | --- |
   | **Url** | The JDBC URL for your database, in the form `jdbc:subprotocol:subname` (for example, `jdbc:oracle:thin:@<host>:<port>:<SID>`). |
   | **Java dependencies** | The JDBC driver JAR files from Unity Catalog volumes. Click **Add JAR Dependency** to add each JAR (for example, `/Volumes/<catalog>/<schema>/<volume_name>/ojdbc11.jar`). |
   | **External options allow list** | Comma-separated list of [Spark data source options](https://spark.apache.org/docs/latest/sql-data-sources-jdbc.html#data-source-option) that querying users can specify at query time. Defaults to `dbtable,query,partitionColumn,lowerBound,upperBound,numPartitions`. Set to an empty value to restrict users to only the options defined on the connection. |
   | **User provided server certificate** | Optional. A PEM-encoded certificate that the JDBC driver trusts when it verifies the database server during the TLS handshake. See [(Optional) Add an SSL certificate](#ssl-certificate). |
   | **Additional Options** | Arbitrary JDBC driver options passed through to the driver as key-value pairs. Use this section to set database credentials (for example, key `user` and key `password`) and any other driver-specific properties. Switch between **UI** and **JSON** input modes as needed. |
9. Click **Create connection**.

OAuth Machine-to-Machine (Beta)

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

When the `jdbc_oauth_m2m_connector` preview is enabled in your workspace, the **Auth type** field appears on the **Connection basics** page with **Static Credential** and **OAuth Machine to Machine** options. To create an OAuth M2M JDBC connection:

1. On the **Connection basics** page, set **Auth type** to **OAuth Machine to Machine**.
2. Click **Next**.
3. On the **Connection details** page, enter the following properties in addition to **Url** and **Java dependencies**:

   | Property | Description |
   | --- | --- |
   | **Client ID** | The OAuth client ID issued for the application. |
   | **Client secret** | The OAuth client secret issued for the application. |
   | **OAuth scope** | Scope to request during the token exchange. Expressed as a space-delimited list of case-sensitive strings. |
   | **Token endpoint** | The OAuth 2.0 token endpoint used to exchange the client credentials for an access token. Usually in the format `https://authorization-server.com/oauth/token`. |
   | **OAuth credential exchange method** | How the client credentials are passed to the token endpoint:  - **header\_and\_body** — credentials are sent in both the `Authorization` header and the request body (default). - **body\_only** — credentials are sent in the request body only. - **header\_only** — credentials are sent in the `Authorization` header only. |
   | **JDBC token parameter name** | The property **KEY** required by the target JDBC driver to accept the OAuth access token. Azure Databricks dynamically populates this parameter **VALUE** with a generated valid OAuth access token. Typical **KEYs**: `access_token`, `oauthToken`, or `password`. Refer to your JDBC driver's documentation for the correct parameter **KEY** name. |
4. Click **Create connection**.

### SQL

Use the `CREATE CONNECTION` SQL command in a notebook or the Databricks SQL query editor.

Static Credential

Run the following command, adjusting the corresponding volume, URL, credentials, and `externalOptionsAllowList`:

```sql
DROP CONNECTION IF EXISTS <JDBC-connection-name>;

CREATE CONNECTION <JDBC-connection-name> TYPE JDBC
ENVIRONMENT (
  java_dependencies '["/Volumes/<catalog>/<Schema>/<volume_name>/JDBC_DRIVER_JAR_NAME.jar"]'
)
OPTIONS (
  url 'jdbc:<database_URL_host_port>',
  user '<user>',
  password '<password>',
  externalOptionsAllowList 'dbtable,query,partitionColumn,lowerBound,upperBound,numPartitions'
);

DESCRIBE CONNECTION <JDBC-connection-name>;
```

**Example: Oracle JDBC connection**

The following example creates a JDBC connection to an Oracle database using the Oracle thin driver. Download the Oracle JDBC driver JAR (for example, `ojdbc11.jar`) from the [Oracle JDBC downloads page](https://www.oracle.com/database/technologies/appdev/jdbc-downloads.html) and upload it to a Unity Catalog volume before running this command.

```sql
CREATE CONNECTION oracle_connection TYPE JDBC
ENVIRONMENT (
  java_dependencies '["/Volumes/my_catalog/my_schema/my_volume_JARs/ojdbc11.jar"]'
)
OPTIONS (
  url 'jdbc:oracle:thin:@<host>:<port>:<SID>',
  user '<oracle_user>',
  password '<oracle_password>',
  externalOptionsAllowList 'dbtable,query'
);
```

OAuth Machine to Machine

Run the following command, adjusting the corresponding volume, URL, credentials, and `externalOptionsAllowList`:

```sql
CREATE CONNECTION <JDBC-connection-name> TYPE JDBC
ENVIRONMENT (
  java_dependencies '["/Volumes/<catalog>/<schema>/<volume_name>/JDBC_DRIVER_JAR_NAME.jar"]'
)
OPTIONS (
  url 'jdbc:<database_URL_host_port>',
  client_id '<client-id>',
  client_secret '<client-secret>',
  oauth_scope '<scope>',
  token_endpoint '<https://authorization-server.com/oauth/token>',
  oauth_credential_exchange_method 'header_and_body',
  jdbc_token_parameter_name '<driver-token-parameter-name>',
  externalOptionsAllowList 'dbtable,query,partitionColumn,lowerBound,upperBound,numPartitions'
);
```

**Example: PostgreSQL JDBC connection with OAuth M2M**

The following example creates a JDBC connection to a PostgreSQL database using OAuth Machine-to-Machine authentication. Download the PostgreSQL JDBC driver JAR (for example, `postgresql-42.7.3.jar`) from the [PostgreSQL JDBC downloads page](https://jdbc.postgresql.org/download/) and upload it to a Unity Catalog volume before running this command. For PostgreSQL deployments configured to accept an OAuth access token in the password field, set `jdbc_token_parameter_name` to `password`.

```sql
CREATE CONNECTION postgres_oauth_connection TYPE JDBC
ENVIRONMENT (
  java_dependencies '["/Volumes/my_catalog/my_schema/my_volume_JARs/postgresql-42.7.3.jar"]'
)
OPTIONS (
  url 'jdbc:postgresql://<host>:<port>/<database>?sslmode=require',
  client_id '<client-id>',
  client_secret '<client-secret>',
  oauth_scope '<scope>',
  token_endpoint 'https://authorization-server.com/oauth/token',
  oauth_credential_exchange_method 'header_and_body',
  jdbc_token_parameter_name 'password',
  externalOptionsAllowList 'dbtable,query'
);
```

The connection owner or manager can add to the connection any extra options supported by the JDBC driver. For security reasons, options defined in the connection can't be overridden at query time.

### (Optional) Add an SSL certificate

If your database server presents a certificate from a private or internal certificate authority that isn't in the default Java trust store, add the certificate to the connection with the `userProvidedServerCertificate` option. Every time the connection is used, Azure Databricks adds the certificate to the default Java trust store of the sandbox that runs the JDBC driver, on any compute that uses the connection. This requires serverless compute or Databricks Runtime 19 and above.

In Catalog Explorer, paste the certificate into the **User provided server certificate** field on the **Connection details** page. In SQL, set the `userProvidedServerCertificate` option. The following example creates a Db2 connection that verifies the server certificate:

```sql
CREATE CONNECTION db2_ssl_connection TYPE JDBC
ENVIRONMENT (
  java_dependencies '["/Volumes/my_catalog/my_schema/my_volume_JARs/db2-driver.jar"]'
)
OPTIONS (
  url 'jdbc:db2://<host>:<ssl-port>/<database>:sslConnection=true;',
  user '<user>',
  password '<password>',
  externalOptionsAllowList 'dbtable,query',
  userProvidedServerCertificate '-----BEGIN CERTIFICATE-----
<certificate-content>
-----END CERTIFICATE-----'
);
```

The certificate only establishes trust. It doesn't turn on SSL. Enable SSL and server certificate verification in the JDBC URL using the parameters that your driver requires, such as `sslConnection=true` for Db2. The driver must validate server certificates against the default Java trust store. Drivers that use their own trust store configuration ignore this certificate.

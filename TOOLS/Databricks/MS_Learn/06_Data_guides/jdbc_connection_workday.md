---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection_workday"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection-workday"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workday Live Data Query

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection-workday)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a JDBC Unity Catalog connection to Workday Live Data Query (LDQ) and query Workday business objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection-workday](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection-workday); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Workday Live Data Query (LDQ)](https://doc.workday.com/admin-guide/en-us/workday-data-cloud/data-out/workday-live-data-query-/workday-live-data-query.html) provides real-time SQL access to Workday's core business objects without ETL or data replication. Workday distributes an LDQ JDBC driver that you install on a Unity Catalog JDBC connection to query Workday from Azure Databricks compute. For the concepts, requirements, authentication methods, and limitations that apply to every JDBC connection, see [JDBC connection](<jdbc_connection/_index.md>).

Authentication uses the JDBC connection's **Static Credential** method. The LDQ driver performs Workday's JWT bearer grant itself, using driver options that you set on the connection: `wd.authn.accessTokenEndpoint`, `wd.authn.clientId`, `wd.authn.isu`, and `wd.authn.privateKey`. Azure Databricks passes these options through to the driver as-is, so Unity Catalog does not perform an OAuth token exchange. Don't use the OAuth Machine-to-Machine method for this connection.

Note

Confirm your compute meets the requirements in [JDBC connection](<jdbc_connection/_index.md>) before you begin. For serverless SQL warehouses, you must also enable the **Enable networking for isolated workloads in Serverless SQL Warehouses** preview.

Note

Access is read-only. Depending on your organization's Workday subscription, you might need to take additional steps to enable Live Data Query for your tenant. See [Get Started with Workday Live Data Query](https://doc.workday.com/admin-guide/en-us/workday-data-cloud/data-out/workday-live-data-query-/workday-live-data-query.html).

## Prerequisites

In addition to the requirements on [JDBC connection](<jdbc_connection/_index.md>):

Workday requirements:

- Generate the Private Key for Workday Live Data Query as part of the Live Data Query prerequisites.
- Enable Live Data Query for your Workday tenant, and set up an Integration System User (ISU) authorized to read the objects you want to query. See [Set Up Live Data Query ISU Authentication in Workday](https://doc.workday.com/admin-guide/en-us/workday-data-cloud/data-out/workday-live-data-query-/set-up-live-data-query-isu-authentication.html) in Workday for the full procedure. Register the ISU's API client with these settings:
  - Jwt Bearer Grant grant type
  - An x509 public key
  - Include Workday Owned Scope selected
    After registering, note the client's Client ID and token endpoint.

Azure Databricks requirements:

- A Unity Catalog volume where you can upload the driver JAR, and a secret scope to hold the private key. See [Secret management](<../26_Security_compliance/secrets/_index.md>).

## Step 1: Install the Workday LDQ JDBC driver

1. Download the current Workday Live Data Query JDBC driver from Workday's [Live Data Query Downloads](https://doc.workday.com/admin-guide/en-us/integrations/workday-data-cloud-downloads/live-data-query-downloads.html).
2. Upload the driver JAR to a Unity Catalog volume, following Step 1 of [JDBC connection](<jdbc_connection/_index.md>).

The driver auto-registers through its `META-INF/services/java.sql.Driver` entry, so you don't set a driver class. The class name differs by driver version, so don't hardcode it.

## Step 2: Create the connection

Store the ISU's private key as a secret first so it isn't exposed on the connection. See [Secret management](<../26_Security_compliance/secrets/_index.md>). Then create a JDBC connection that points at your Workday host and carries the LDQ driver's authentication options.

Create the connection with SQL. The Catalog Explorer wizard isn't used for this connection: its **Additional Options** store values as literal strings, so it can't express the `secret(...)` reference that `wd.authn.privateKey` requires.

Run the following command in a notebook or the Databricks SQL query editor:

```sql
CREATE CONNECTION workday_ldq TYPE JDBC
ENVIRONMENT (
  java_dependencies '["/Volumes/<catalog>/<schema>/<volume>/<workday-ldq-driver>.jar"]'
)
OPTIONS (
  url 'jdbc:workday://<workday-data-service-host>:443',
  `wd.authn.accessTokenEndpoint` 'https://<workday-host>/ccx/oauth2/<tenant>/token',
  `wd.authn.clientId` '<client-id>',
  `wd.authn.isu` '<isu-name>',
  `wd.authn.privateKey` secret('<secret-scope>','<secret-key>'),
  externalOptionsAllowList 'dbtable,query,partitionColumn,lowerBound,upperBound,numPartitions,fetchSize'
);
```

- `url`: your Workday Data Service host on port 443.
- `wd.authn.*`: the LDQ driver's JWT-bearer-grant inputs, and the only authentication this connection uses. Keep them as static connection options so they're hidden from querying users. Don't add them to `externalOptionsAllowList`.
- `wd.authn.accessTokenEndpoint`: the token endpoint shown for your registered API client, in the form `https://<workday-host>/ccx/oauth2/<tenant>/token`.
- `wd.authn.privateKey`: reference the ISU's RSA private key as a secret rather than pasting it inline.
- `externalOptionsAllowList`: the Spark data source options querying users can set. Only options in this list can be passed at query time, so it includes `fetchSize` — users must be able to lower it if they hit the driver's 400 MiB memory limit. See [JDBC connection limitations](<jdbc_connection/08_Limitations.md#limitations>).

The generic `user` and `password` OPTIONS aren't needed for Workday LDQ — authentication is entirely through `wd.authn.*`. You can include them for readability, but they're ignored.

## Step 3: Grant access and query

Grant the `USE CONNECTION` privilege, then query Workday with the `remote_query` SQL function or the Spark JDBC data source. The `query` runs in Workday's SQL dialect, and objects use three-level names (for example, `workday_core.public.<table>`).

```sql
GRANT USE CONNECTION ON CONNECTION workday_ldq TO `<user-or-group>`;
```

Discover which objects the ISU can read, and an object's columns, from the driver's JDBC metadata (`system.jdbc.tables`, `system.jdbc.columns`):

```sql
-- Objects the ISU is authorized to read
SELECT * FROM remote_query('workday_ldq', query => 'SELECT * FROM system.jdbc.tables');

-- Columns of one object (filter the returned results in Databricks)
SELECT * FROM remote_query('workday_ldq', query => 'SELECT * FROM system.jdbc.columns')
WHERE table_schem = 'public' AND table_name = 'supervisory_organization';
```

Important

Don't `SELECT *` from a Workday object. Many objects include multi-valued (`ARRAY`/`STRUCT`) columns that the JDBC type mapping can't return, which fails with `UNRECOGNIZED_SQL_TYPE`. Project the scalar columns you need instead.

Then query the scalar columns you need:

### SQL

```sql
SELECT * FROM remote_query('workday_ldq',
  query => 'SELECT id, workday_id, display_id FROM workday_core.public.supervisory_organization LIMIT 100');
```

### Python

```python
df = (
  spark.read.format('jdbc')
  .option('databricks.connection', 'workday_ldq')
  .option('query', 'SELECT id, workday_id, display_id FROM workday_core.public.supervisory_organization LIMIT 100')
  .load()
)

df.display()
```

## Limitations

The limitations on [JDBC connection](<jdbc_connection/_index.md>) apply. In addition, Workday LDQ access is read-only, and Workday enforces its own guardrails. For the current Workday limitations, see [Get Started with Workday Live Data Query](https://doc.workday.com/admin-guide/en-us/workday-data-cloud/data-out/workday-live-data-query-/workday-live-data-query.html).

## Additional resources

- Use the [`remote_query` function](<remote_queries/_index.md>)
- Learn more about [JDBC connection](<jdbc_connection/_index.md>)
- Manage [secrets](<../26_Security_compliance/secrets/_index.md>)

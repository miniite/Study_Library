---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/external_apps_connect/04_6_Run_and_verify_the_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect external app to Lakebase using SDK - 6. Run and verify the connection

[← 5. Add connection code](<03_5_Add_connection_code.md>) · [overview ↑](<_index.md>) · section 4/4 of [Connect external app to Lakebase using SDK](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Connect external applications to Lakebase using the Databricks SDK with OAuth token rotation (Python, Java, Go)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Python

**Install dependencies:**

```bash
pip install databricks-sdk psycopg[binary,pool]
```

**Run:**

```python
# Save all the code from step 5 (above) as db.py, then run:
from db import get_connection_pool

pool = get_connection_pool()
with pool.connection() as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT current_user, current_database()")
        print(cur.fetchone())
```

**Expected output:**

```
('c00f575e-d706-4f6b-b62c-e7a14850571b', 'databricks_postgres')
```

If `current_user` matches your service principal client ID from step 1, OAuth token rotation is working.

### Java

**Note:** This assumes you have a Maven project with the dependencies from the Java example above in your `pom.xml`.

**Install dependencies:**

```bash
mvn install
```

**Run:**

```bash
mvn exec:java -Dexec.mainClass="com.example.LakebaseConnection"
```

**Expected output:**

```
User: c00f575e-d706-4f6b-b62c-e7a14850571b
Database: databricks_postgres
```

If the user matches your service principal client ID from step 1, OAuth token rotation is working.

### Go

**Install dependencies:**

```bash
go mod init myapp
go get github.com/databricks/databricks-sdk-go
go get github.com/jackc/pgx/v5
```

**Run:**

```bash
go run main.go
```

**Expected output:**

```
Connected as: c00f575e-d706-4f6b-b62c-e7a14850571b to database: databricks_postgres
```

If the user matches your service principal client ID from step 1, OAuth token rotation is working.

**Note:** First connection after idle may take longer as Lakebase starts compute from zero.

## Troubleshooting

| Error | Fix |
| --- | --- |
| "API is disabled for users without workspace-access entitlement" | Enable "Workspace access" for the service principal (step 1). |
| "Role does not exist" or auth fails | Create the OAuth role via SQL (step 2), not the UI. |
| "Connection refused" or "Endpoint not found" | Use `ENDPOINT_NAME` format `projects/<id>/branches/<id>/endpoints/<id>`; endpoint ID is in the host. |
| "Invalid user" or "User not found" | Set `PGUSER` to the service principal client ID (UUID), not the display name. |

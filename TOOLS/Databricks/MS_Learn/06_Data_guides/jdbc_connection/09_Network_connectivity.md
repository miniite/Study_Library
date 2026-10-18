---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection/09_Network_connectivity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JDBC connection - Network connectivity

[← Limitations](<08_Limitations.md>) · [FAQ →](<10_FAQ.md>) · section 9/10 of [JDBC connection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn how to connect to external databases using JDBC with Unity Catalog connections, including driver installation, query options, and migration guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Network connectivity from your compute resource to the target database system is required. See [Networking recommendations for Lakehouse Federation](<../networking.md>) for general networking guidance.

### Classic compute: standard and dedicated clusters

Azure Databricks VNets are configured to allow only Spark clusters. To connect to another infrastructure, place the target database system in a different VNet and use VNet peering. After VNet peering is established, check your connectivity with the `connectionTest` UDF on the cluster or warehouse.

If your Azure Databricks workspace and target database systems are in the same VNet, Databricks recommends one of the following:

- Use serverless compute.
- Configure your target database to allow TCP and UDP traffic over ports 80 and 443, and specify these ports in the connection.

### Serverless

When using your JDBC connection on serverless compute, you can [configure a firewall for serverless compute access](<../../26_Security_compliance/serverless_firewall_config/_index.md>) to the target database system by adding outbound IPs to an allowlist. Alternatively, you can [configure private connectivity](<../../26_Security_compliance/serverless_private_link/_index.md>).

### Connectivity test

To test the connectivity between the Azure Databricks compute and your database system, use the following UDF:

```sql
CREATE OR REPLACE TEMPORARY FUNCTION connectionTest(host string, port string) RETURNS string LANGUAGE PYTHON AS $$
import subprocess
try:
    command = ['nc', '-zv', host, str(port)]
    result = subprocess.run(command, stdout=subprocess.PIPE, stderr=subprocess.PIPE)
    return str(result.returncode) + "|" + result.stdout.decode() + result.stderr.decode()
except Exception as e:
    return str(e)
$$;

SELECT connectionTest('<database-host>', '<database-port>');
```

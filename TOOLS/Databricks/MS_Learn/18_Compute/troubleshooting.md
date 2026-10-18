---
id: "TOOLS/Databricks/MS_Learn/18_Compute/troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot compute issues

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to troubleshoot potential compute start-up issues, such as an unresponsive compute resource or a metastore issue.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides you with resources you can use in the event you need to troubleshoot compute behavior in your workspace. The topics in this article relate to compute start-up issues.

For other troubleshooting articles, see:

- [Debugging with the Spark UI](<debugging_spark_ui.md>)
- [Diagnose cost and performance issues using the Spark UI](<spark_ui_guide.md>)
- [Handling large queries in interactive workflows](<query_watchdog.md>).

## Use Genie Code to debug compute environment errors

[Genie Code](<../11_Genie/features_capabilities.md>) can help diagnose and suggest fixes for library installation errors.

On the compute's **Libraries** page, a **![Genie code avatar icon.](<../_media/sparklecolorfillicon_2e164d_512306.svg>) Diagnose error** button appears next to the failed package name and on the details modal that pops up when you click on the failed package. Click **![Genie code avatar icon.](<../_media/sparklecolorfillicon_2e164d_512306.svg>) Diagnose error** to use Genie Code to help you debug. Genie Code will diagnose the error and suggest possible solutions.

![Use Assistant to debug compute library installation errors.](<../_media/compute_assisant_463a98_1420bb.png>)

You can also use Genie Code to debug compute environment errors within a notebook. See [Debug environment errors](<../11_Genie/code_assistant/_index.md>).

## A new compute does not respond or “compute plane network is misconfigured” event log error

**Issue**: After what seems like a successful workspace deployment, your first test compute doesn't respond. After approximately 20-30 minutes, if you check your [compute event log](<clusters_manage/_index.md>), you see an error message like the following:

`The compute plane network is misconfigured. Please verify that the network for your compute plane is configured correctly. Error message: Node daemon ping timeout in 600000 ms …`

**Cause**: The previous error message indicates that the routing or the firewall is incorrect. Azure Databricks requested VM instances for a new compute, but encountered a long delay waiting for the VM instance to bootstrap and connect to the control plane. The compute manager terminates the instances and reports this error.

**Recommended fix**: Your network configuration must allow compute node instances to successfully connect to the [Databricks control plane](<../17_Architecture/high_level_architecture.md>). For a faster troubleshooting technique than using a compute, you can deploy a VM instance into one of the workspace subnets and do typical network troubleshooting steps like `nc`, `ping`, `telnet`, or `traceroute`.

See [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region) for access domains, IPs, and relay CNAMEs by region. For the Artifact Storage, ensure that there's a successful networking path to Azure blob storage.

The following example uses the Azure region `westus`:

```
# Verify access to the web application
nc -zv 40.118.174.12 443
nc -zv 20.42.129.160 443

# Verify access to the secure compute connectivity relay
nc -zv tunnel.westus.azuredatabricks.net 443

# Verify Artifact Blob storage access
nc -zv dbartifactsprodwestus.blob.core.windows.net 443
nc -zv arprodwestusa1.blob.core.windows.net 443
..
nc -zv arprodwestusa15.blob.core.windows.net 443
nc -zv dbartifactsprodwestus2.blob.core.windows.net 443

# Verify Metastore Database access
nc -zv consolidated-westus-prod-metastore.mysql.database.azure.com 3306
nc -zv consolidated-westus-prod-metastore-addl-1.mysql.database.azure.com 3306
nc -zv consolidated-westus-prod-metastore-addl-2.mysql.database.azure.com 3306
nc -zv consolidated-westus-prod-metastore-addl-3.mysql.database.azure.com 3306
nc -zv consolidated-westus2c2-prod-metastore-addl-1.mysql.database.azure.com 3306

# Verify Log Blob storage access
nc -zv dblogprodwestus.blob.core.windows.net 443
```

If the previous commands return correctly, the networking path might be configured correctly but there might be another issue if you are using a firewall. The firewall might have deep packet inspection, SSL inspection, or something else that causes Azure Databricks commands to fail. Using a VM instance in the Azure Databricks subnet, run the following command, replacing `<token>` with your personal access token and `<workspace-url>` with the URL for your workspace:

`curl -X GET -H 'Authorization: Bearer <token>' [https://](https://):re[workspace-url]/api/2.0/clusters/spark-versions`

If the previous request fails, run the command again with the `-k` option to remove SSL verification. If this works, then the firewall is causing an issue with SSL certificates.

Look at the SSL certificates by running the following command, replacing `<workspace-url>` with the URL for your workspace:

`openssl s_client -showcerts -connect <workspace-url>:443`

The previous command shows the return code and the Azure Databricks certificates. If it returns an error, your firewall might be misconfigured.

Note that SSL issues are not networking layer issues. Viewing traffic at the firewall doesn't show these SSL issues. Looking at source and destination requests works as expected.

## Problems using your metastore or compute event log includes METASTORE\_DOWN events

**Issue**: Your workspace seems to be set up and you can set up compute, but you have `METASTORE_DOWN` events in your [compute event log](<clusters_manage/_index.md>), or your [metastore](https://learn.microsoft.com/en-us/azure/databricks/archive/external-metastores/) doesn't seem to work.

**Recommended fix**: Confirm whether you use a Web Application Firewall (WAF) like Squid proxy. Compute members must connect to several services that don't work over a WAF.

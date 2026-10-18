---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/14_HIVEMETASTORE_CONNECTIVITY_FAILURE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - HIVEMETASTORE\_CONNECTIVITY\_FAILURE

[← GLOBAL\_INIT\_SCRIPT\_FAILURE](<13_GLOBAL_INIT_SCRIPT_FAILURE.md>) · [INIT\_SCRIPT\_FAILURE →](<15_INIT_SCRIPT_FAILURE.md>) · section 14/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The cluster cannot connect to the Hive Metastore because the required network port 3306 is not open from the classic compute plane to the Azure Databricks control plane.

**Example error message**

```
Azure Databricks classic compute plane will require connectivity to the Azure Databricks control plane over port 3306. Error message: Hive metastore connectivity check failed for <hms-url>
```

**Troubleshooting steps**

1. If [`requiredNsgRules`](<../../26_Security_compliance/privatelink_concepts/_index.md>) is set to `AllRules` on your workspaces, confirm that the Network Security Groups (NSGs) on your public or private subnets allow outbound connections from your virtual network to the `AzureDatabricks` service tag for port 3306.
2. If you use [back-end Private Link](<../../26_Security_compliance/private_link_standard/_index.md>), confirm that your private endpoints allow connections on port 3306 if you are using an NSG on the private endpoint.
3. Verify that all your firewall solutions allow [port 3306](<../../26_Security_compliance/privatelink_concepts/07_Azure_Databricks_private_endpoints.md#key-considerations>) on the classic compute plane network of your workspaces.
4. If you are using user-defined routes (UDRs), verify that you are using Azure Databricks [service tags](<../../26_Security_compliance/udr.md#azure-service-tags>) instead of allow-listing individual routes to the Azure Databricks service.
5. To verify connectivity, start a single-node classic (non-serverless) compute resource using the latest Databricks Runtime version and run the following verification script in a notebook:

   ```python
   import subprocess

   workspace_url = spark.conf.get("spark.databricks.workspaceUrl")
   host = subprocess.run(
       f"dig +short {workspace_url} | tail -n1",
       shell=True, capture_output=True, text=True
   ).stdout.strip()

   # Port 3306 check
   r1 = subprocess.run(
       f"nc -w2 -vz {host} 3306",
       shell=True, capture_output=True, text=True
   )
   if r1.returncode == 0:
       print("Port 3306 Connectivity: Success")
   else:
       print(f"Port 3306 Connectivity: Failure - check NSG/firewall/UDR configuration\n{r1.stdout}{r1.stderr}")

   # Metastore connectivity check
   r2 = subprocess.run(
       "openssl s_client -starttls mysql -tls1_2 -ignore_unexpected_eof "
       "-connect consolidated-westus-prod-metastore.mysql.database.azure.com:9207",
       shell=True, capture_output=True, text=True
   )
   if r2.returncode == 0:
       print("Metastore Connectivity: Success")
   else:
       print(f"Metastore Connectivity: Failure - check metastore connectivity\n{r2.stdout}{r2.stderr}")
   ```

   Both checks must show "Success". If either fails, review your NSG, firewall, and UDR configuration.

**Recommended fix**

Update your network configuration to allow outbound connectivity from the classic compute plane to the Azure Databricks control plane on ports 3306 and rerun the validation script to confirm connectivity.

If you've completed your Unity Catalog migration or federated your Hive metastore as a foreign catalog that is governed by Unity Catalog, you can now [Disable access to the Hive metastore](<../../27_Unity_Catalog/disable_hms.md>).

Contact your Azure Databricks account team or file a support request if the issue persists after verifying the network configuration.

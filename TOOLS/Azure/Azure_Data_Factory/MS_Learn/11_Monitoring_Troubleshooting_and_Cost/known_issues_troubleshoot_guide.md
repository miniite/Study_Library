---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/known_issues_troubleshoot_guide"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/known-issues-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Factory known issues

**Learn page** · `troubleshooting-known-issue` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/known-issues-troubleshoot-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the currently known issues with Azure Data Factory and their possible workarounds or resolutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/known-issues-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/known-issues-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page lists the known issues in Azure Data factory. Before submitting [an Azure support request](https://portal.azure.com/#blade/Microsoft_Azure_Support/HelpAndSupportBlade/newsupportrequest), review this list to see if the issue that you're experiencing is already known and being addressed.

## Active known issues

|ADF Component|Known Issue |Status|
|:---------|:---------|:---------|
|Snow Flake Connector Issue|[Intermittent data retrieval issue with LookUp using the Snowflake Connector V2](#intermittent-data-retrieval-issue-with-lookup-using-the-snowflake-connector-v2)|Has workaround|
|Self-Hosted IR IP Address Retrieval Issue in Azure Data Factory Studio|[Issue Retrieving IP Address for Self-hosted IR in Azure Data Factory Studio](#issue-retrieving-ip-address-for-self-hosted-ir-in-azure-data-factory-studio)|Has workaround|

## Recently ADF Closed known issues

|ADF Component|Issue|Status|Date Resolved|
|---------|---------|---------|---------|

### Intermittent data retrieval issue with LookUp using the Snowflake Connector v2

Intermittently, lookup queries against Snowflake return no values even when results are expected. No errors are generated, and the lookup activity completes successfully. This issue has been observed with Managed VNet IR and SHIR.

**Workaround**: Add an If-condition activity after the Lookup to check its output. If the Lookup returns data, proceed without further action. If no data is returned, re-execute the Lookup activity.
![Diagram of Snowflake v2 Known issue.](<../_media/snowflake_rcs_c2ebfd.png>)

### Issue Retrieving IP Address for Self-hosted IR in Azure Data Factory Studio

When attempting to retrieve the IP address for a Self-hosted Integration Runtime in Azure Data Factory Studio by navigating to Manage -> Integration Runtimes -> selecting the specific Self-hosted IR -> Nodes -> Get IP Address, users may encounter a 'Failed' message

**Impacted regions**: This issue affects East Asia, South East Asia and all regions in US, including West US, West US 2, West US 3, East US, East US 2,  West Central US, South Central US, North Central US, Central US and US Fairfax.

**Estimated ETA**: The rollout of the fix is scheduled in December.

**Workaround**: To find out SHIR outbound IP, customers can visit the website e.g. [https://whatismyipaddress.com/](https://whatismyipaddress.com/) on the SHIR machine, assuming no proxy is configured on it.

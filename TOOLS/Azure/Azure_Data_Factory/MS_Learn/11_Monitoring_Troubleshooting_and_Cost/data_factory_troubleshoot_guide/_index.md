---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_troubleshoot_guide"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse pipelines

**Learn page, split into 48 sections** · `troubleshooting` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to troubleshoot external control activities in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article explores common troubleshooting methods for external control activities in Azure Data Factory and Synapse pipelines.

## Sections (read in order)

1. [Connector and copy activity + Azure Databricks](<01_Connector_and_copy_activity_Azure.md>)
2. [Azure Data Lake Analytics](<02_Azure_Data_Lake_Analytics.md>)
3. [Azure Functions](<03_Azure_Functions.md>)
4. [Azure Machine Learning](<04_Azure_Machine_Learning.md>)
5. [Azure Synapse Analytics](<05_Azure_Synapse_Analytics.md>)
6. [Common](<06_Common.md>)
7. [Custom](<07_Custom.md>)
8. [HDInsight - Error code: 206](<08_HDInsight_Error_code_206.md>)
9. [HDInsight - Error code: 207](<09_HDInsight_Error_code_207.md>)
10. [HDInsight - Error code: 208](<10_HDInsight_Error_code_208.md>)
11. [HDInsight - Error code: 2300](<11_HDInsight_Error_code_2300.md>)
12. [HDInsight - Error code: 2301](<12_HDInsight_Error_code_2301.md>)
13. [HDInsight - Error code: 2302](<13_HDInsight_Error_code_2302.md>)
14. [HDInsight - Error code: 2303](<14_HDInsight_Error_code_2303.md>)
15. [HDInsight - Error code: 2304](<15_HDInsight_Error_code_2304.md>)
16. [HDInsight - Error code: 2305](<16_HDInsight_Error_code_2305.md>)
17. [HDInsight - Error code: 2306](<17_HDInsight_Error_code_2306.md>)
18. [HDInsight - Error code: 2310](<18_HDInsight_Error_code_2310.md>)
19. [HDInsight - Error code: 2312](<19_HDInsight_Error_code_2312.md>)
20. [HDInsight - Error code: 2313](<20_HDInsight_Error_code_2313.md>)
21. [HDInsight - Error code: 2328](<21_HDInsight_Error_code_2328.md>)
22. [HDInsight - Error code: 2329](<22_HDInsight_Error_code_2329.md>)
23. [HDInsight - Error code: 2331](<23_HDInsight_Error_code_2331.md>)
24. [HDInsight - Error code: 2340](<24_HDInsight_Error_code_2340.md>)
25. [HDInsight - Error code: 2341](<25_HDInsight_Error_code_2341.md>)
26. [HDInsight - Error code: 2342](<26_HDInsight_Error_code_2342.md>)
27. [HDInsight - Error code: 2343](<27_HDInsight_Error_code_2343.md>)
28. [HDInsight - Error code: 2345](<28_HDInsight_Error_code_2345.md>)
29. [HDInsight - Error code: 2346](<29_HDInsight_Error_code_2346.md>)
30. [HDInsight - Error code: 2347](<30_HDInsight_Error_code_2347.md>)
31. [HDInsight - Error code: 2348](<31_HDInsight_Error_code_2348.md>)
32. [HDInsight - Error code: 2350](<32_HDInsight_Error_code_2350.md>)
33. [HDInsight - Error code: 2351](<33_HDInsight_Error_code_2351.md>)
34. [HDInsight - Error code: 2352](<34_HDInsight_Error_code_2352.md>)
35. [HDInsight - Error code: 2353](<35_HDInsight_Error_code_2353.md>)
36. [HDInsight - Error code: 2354](<36_HDInsight_Error_code_2354.md>)
37. [HDInsight - Error code: 2355](<37_HDInsight_Error_code_2355.md>)
38. [HDInsight - Error code: 2356](<38_HDInsight_Error_code_2356.md>)
39. [HDInsight - Error code: 2357](<39_HDInsight_Error_code_2357.md>)
40. [HDInsight - Error code: 2358](<40_HDInsight_Error_code_2358.md>)
41. [HDInsight - Error code: 2359](<41_HDInsight_Error_code_2359.md>)
42. [HDInsight - Error code: 2360](<42_HDInsight_Error_code_2360.md>)
43. [HDInsight - Error code: 2361](<43_HDInsight_Error_code_2361.md>)
44. [HDInsight - Error code: 2362](<44_HDInsight_Error_code_2362.md>)
45. [HDInsight - SSL error when linked service using HDInsight ESP cluster](<45_HDInsight_SSL_error_when_linked_se.md>)
46. [HDInsight - HDI activity stuck in preparing for cluster](<46_HDInsight_HDI_activity_stuck_in_pr.md>)
47. [Web activity](<47_Web_activity.md>)
48. [General](<48_General.md>)

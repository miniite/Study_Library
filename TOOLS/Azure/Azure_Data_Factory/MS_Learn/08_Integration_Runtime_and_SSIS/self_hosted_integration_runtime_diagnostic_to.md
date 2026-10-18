---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/self_hosted_integration_runtime_diagnostic_to"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-diagnostic-tool"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic tool for self-hosted integration runtime

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-diagnostic-tool)

<!-- explainer:start -->
> **From Microsoft Learn** - Diagnostic tool for self-hosted integration runtime
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-diagnostic-tool](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-diagnostic-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The self-hosted integration runtime is the compute infrastructure that Azure Data Factory uses to provide data-integration capabilities across different network environments. The installation of a self-hosted integration runtime needs an on-premises machine or a virtual machine inside a private network. Sometimes, it's hard to investigate issues in on-premises machines, such as network, firewall, dependency, or OS-related issues. This article describes a new diagnostic tool to troubleshoot problems in on-premises environments.

The tool runs a series of test scenarios on the self-hosted integration runtime machine. Every scenario has typical health check cases for common issues. Customers can trigger the "troubleshoot problems" feature if they encounter issues. The tool collects the customer environment information and executes the health check cases. 

## Get started 
There are two ways to run the diagnostic tool to detect possible issues:

- When you install a self-hosted integration runtime in an on-premises machine, you can access the troubleshooting feature from the Configuration Manager. If you encounter issues, select **Troubleshoot Problems** to run the diagnostic tool. You can also select this same option on the **Diagnostics** tab after installation.

   ![Screenshot that shows how to troubleshoot problems by using the Runtime Configuration Manager.](<../_media/troubleshoot_ui_054f68.png>)
   
- You can also start the diagnostic tool from the command line:

   ```console
   dmgcmd.exe -ts [AUTH_KEY]
   ```

## Diagnostic result
The execution result and detail log messages are generated as a HTML report. You can review the error and get the suggested mitigation methods or public documents URL from the report.

![Screenshot that shows the diagnostic process.](<../_media/diagnostic_process_497f98.png>)

![Screenshot that shows the diagnostic result report.](<../_media/diagnostic_report_032952.png>)

## Related content

- Review [integration runtime concepts in Azure Data Factory](<concepts_integration_runtime/_index.md>).

- Learn how to [create a self-hosted integration runtime in the Azure portal](<create_self_hosted_integration_runtime/_index.md>).

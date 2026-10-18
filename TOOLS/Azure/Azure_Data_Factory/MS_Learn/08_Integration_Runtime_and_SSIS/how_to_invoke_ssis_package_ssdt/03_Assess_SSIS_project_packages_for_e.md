---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_ssdt/03_Assess_SSIS_project_packages_for_e"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssdt"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Execute SSIS packages in Azure from SSDT - Assess SSIS project\packages for executions in Azure

[← Connect Azure-enabled projects to SSIS in Azure Data Factory](<02_Connect_Azure_enabled_projects_to.md>) · [Execute SSIS packages in Azure →](<04_Execute_SSIS_packages_in_Azure.md>) · section 3/5 of [Execute SSIS packages in Azure from SSDT](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to execute SSIS packages in Azure from SSDT.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssdt](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssdt); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Assessing single or multiple packages

Before executing your packages in Azure, you can assess them to surface any potential cloud compatibility issues. These include migration blockers and additional information that you should be aware of. 
-  You have the options to assess single packages one-by-one or all packages at the same time under your project.

   ![Assess package](<../../_media/ssdt_azure_assess_package_936364.png>)

   ![Assess project](<../../_media/ssdt_azure_assess_project_6ce84e.png>)

-  On the **Assessment Report** window of SSDT, you can find all potential cloud compatibility issues that are surfaced, each with its own detailed description and recommendation. You can also export the assessment report into a CSV file that can be shared with anyone who should mitigate these issues. 

   ![Assessment report](<../../_media/ssdt_azure_assess_project_result_eb5eaf.png>)

### Suppressing assessment rules

Once you're sure that some potential cloud compatibility issues aren't applicable or have been properly mitigated in your packages, you can suppress the relevant assessment rules that surface them. This will reduce the noise in your subsequent assessment reports.
-  Select the **Configure Assessment Rule Suppression** link in **Assessment Report** window of SSDT to pop up the **Assessment Rule Suppression Settings** window, where you can select the assessment rules to suppress.

   ![Assessment rule suppression settings](<../../_media/ssdt_azure_assessment_rule_suppression_s_fa38ae.png>)

-  Alternatively, right-click on your project node in the Solution Explorer window of SSDT to pop up a menu. Select the **Azure-Enabled Settings** item in **SSIS in Azure Data Factory** submenu to pop up a window containing your project property pages. Select the **Suppressed Assessment Rule IDs** property in **Azure-Enabled Settings** section. Finally, select its ellipsis (**...**) button to pop up the **Assessment Rule Suppression Settings** window, where you can select the assessment rules to suppress.

   ![Azure-enabled settings](<../../_media/ssdt_azure_enabled_azure_enabled_setting_3f53ff.png>)

   ![Assessment rule suppression settings via Azure-enabled settings](<../../_media/ssdt_azure_assessment_rule_suppression_s_f4ec55.png>)

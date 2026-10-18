---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/deployment_zip_push/10_Download_your_function_app_files"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Package-based deployment for Azure Functions - Download your function app files

[← Download your function app files](<09_Download_your_function_app_files.md>) · [overview ↑](<_index.md>) · section 10/10 of [Package-based deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn how to create and deploy a package file and run your Azure Functions directly from the package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you created your functions by using the editor in the Azure portal, you can download your existing function app project as a .zip file in one of these ways:

**Azure portal**

  1. Sign in to the [Azure portal](https://portal.azure.com), and then go to your function app.

  2. On the **Overview** tab, select **Download app content**. Select your download options, and then select **Download**.

  ![Screenshot shows the Azure portal page to download the function app project.](<../../_media/download_project_24578e.png>)

  The downloaded .zip file is in the correct format to be republished to your function app by using .zip push deployment. The portal download can also add the files needed to open your function app directly in Visual Studio.

**REST APIs**

  Use the following deployment GET API to download the files from your `<FUNCTION_APP>` project:

  ```http
  https://<FUNCTION_APP>.scm.azurewebsites.net/api/zip/site/wwwroot/
  ```

  Including `/site/wwwroot/` ensures your zip file includes only the function app project files and not the entire site. If you're not already signed in to Azure, you're prompted to do so.

---

For apps deployed by using CI/CD, keep the source project in source control and retain ready-to-run build artifacts according to your release retention policy. A source archive downloaded from a repository isn't a deployment package. Use your deployment workflow to build and deploy the project.

## Related content

- [Deployment technologies in Azure Functions](<../functions_deployment_technologies/_index.md>)
- [Continuous deployment for Azure Functions](<../functions_continuous_deployment/_index.md>)
- [Automate resource deployment for your function app](<../../04_Languages_and_Development/functions_infrastructure_as_code/_index.md>)

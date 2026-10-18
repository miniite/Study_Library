---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/deployment_zip_push/09_Download_your_function_app_files"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Package-based deployment for Azure Functions - Download your function app files

[← Deployment customization](<08_Deployment_customization.md>) · [Download your function app files →](<10_Download_your_function_app_files.md>) · section 9/10 of [Package-based deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn how to create and deploy a package file and run your Azure Functions directly from the package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you need the exact package that your app currently runs, download it from the Blob Storage container configured for your app's deployments:

1. In your function app page in the [Azure portal](https://portal.azure.com), expand **Settings**, and then select **Deployment settings**.

1. Under **Application package location**, note the storage account and container used for deployments.

1. Go to that storage account, expand **Data storage**, and then select **Containers**.

1. Select the deployment container, select the current package, and then select **Download**.

The downloaded package contains the built app content that you deployed, which might differ from your source project. Each deployment overwrites the current package, and the deployment container doesn't provide deployment history.

For apps deployed by using CI/CD, keep the source project in source control and retain ready-to-run build artifacts according to your release retention policy. Use a retained artifact to redeploy a specific release. Use the package in the deployment container when you need the exact package that the app currently runs or when the original artifact is no longer available.

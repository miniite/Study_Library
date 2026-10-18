---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_first_function_terraform"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-terraform"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create and deploy Azure Functions resources from Terraform

**Learn page** · `quickstart` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-terraform)

<!-- explainer:start -->
> **From Microsoft Learn** - In this quickstart article, you create a function app in a Flex Consumption plan, along with the resource group, storage account, and blob storage container required by the app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-terraform](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this quickstart, you use Terraform to create a function app in a Flex Consumption plan in Azure Functions, along with other required Azure resources. The Flex Consumption plan provides serverless hosting that lets you run your code on demand without explicitly provisioning or managing infrastructure. The function app runs on Linux and is configured to use Azure Blob storage for code deployments.

> [!div class="checklist"]
> * Create an Azure resource group with a unique name.
> * Generate a random string of 13 lowercase letters to name resources.
> * Create a storage account in Azure.
> * Create a blob storage container in the storage account.
> * Create a Flex Consumption plan in Azure Functions.
> * Create a function app with a Flex Consumption plan in Azure.
> * Output the names of the resource group, storage account, service plan, function app, and Azure Functions Flex Consumption plan.

## Prerequisites

- Create an Azure account with an active subscription. You can [create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- [Install and configure Terraform](https://learn.microsoft.com/en-us/azure/developer/terraform/quickstart-configure).
- [Install the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) to obtain the subscription ID or run in [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/cloud-shell/overview).

## Implement the Terraform code

The sample code for this article is located in the [Azure Terraform GitHub repo](https://github.com/Azure/terraform/tree/master/quickstart/101-azure-functions). You can view the log file containing the [test results from current and previous versions of Terraform](https://github.com/Azure/terraform/tree/master/quickstart/101-azure-functions/TestRecord.md). See more [articles and sample code showing how to use Terraform to manage Azure resources](https://learn.microsoft.com/en-us/azure/terraform).

1. Create a directory in which to test and run the sample Terraform code, and make it the current directory.

1. Create a file named `main.tf`, and insert the following code:
    :::code language="Terraform" source="~/terraform_samples/quickstart/101-azure-functions/main.tf":::

1. Create a file named `outputs.tf`, and insert the following code:
    :::code language="Terraform" source="~/terraform_samples/quickstart/101-azure-functions/outputs.tf":::

1. Create a file named `providers.tf`, and insert the following code:
    :::code language="Terraform" source="~/terraform_samples/quickstart/101-azure-functions/providers.tf":::

1. Create a file named `variables.tf`, and insert the following code:
    :::code language="Terraform" source="~/terraform_samples/quickstart/101-azure-functions/variables.tf":::

1. Use this Azure CLI command to set the `ARM_SUBSCRIPTION_ID` environment variable to the ID of your current subscription:

    ```azurecli
    export ARM_SUBSCRIPTION_ID=$(az account show --query "id" --output tsv)
    ```

    You must have this variable set for Terraform to be able to authenticate to your Azure subscription.

## Initialize Terraform

## Create a Terraform execution plan

Run [terraform plan](https://www.terraform.io/docs/commands/plan.html) to create an execution plan.

Make sure that `runtime_version` matches the language stack version you verified locally. Select your preferred language stack at the [top](#top) of the article.

## Apply a Terraform execution plan

## Verify the results

The `outputs.tf` file returns these values for your new function app:

| Value | Description |
| --- | --- |
| `resource_group_name` | The name of the resource group you created. |
| `sa_name` | The name of the Azure storage account required by the Functions host. | 
| `asp_name` | The name of the Flex Consumption plan that hosts your new app. |
| `fa_name` | The name of your new function app. |
| `fa_url` | The URL of your new function app endpoint. | 

Open a browser and browse to the URL location in `fa_url`. You can also use the [terraform output](https://developer.hashicorp.com/terraform/cli/commands/output) command to review these values at a later time.

![Screenshot of Azure Functions app 'Welcome page'.](<../_media/function_app_terraform_f4633f.png>)

## Clean up resources

## Troubleshoot Terraform on Azure

[Troubleshoot common problems when using Terraform on Azure](https://learn.microsoft.com/en-us/azure/developer/terraform/troubleshoot).

## Next steps

You can now deploy a code project to the function app resources you created in Azure. 

You can create, verify, and deploy a code project to your new function app from these local environments:

**Command prompt**

1. [Create the local code project](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local#create-your-local-project)
1. [Verify locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local#run-a-local-function)
1. [Publish to Azure](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local#publish)

**Visual Studio Code**

1. [Create the local code project](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs-code#create-an-azure-functions-project)
1. [Verify locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs-code#run-functions-locally)
1. [Publish to Azure](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs-code#republish-project-files)
 
**Visual Studio**

1. [Create the local code project](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs#create-an-azure-functions-project)
1. [Verify locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs#run-functions-locally)
1. [Publish to Azure](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs#publish-to-azure)

---

---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_private_site_access/06_Create_a_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Establish Azure Functions private site access - Create a function

[← Access the functions app](<05_Access_the_functions_app.md>) · [overview ↑](<_index.md>) · section 6/6 of [Tutorial: Establish Azure Functions private site access](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn to set up Azure virtual network private site access for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The next step in this tutorial is to create an HTTP-triggered Azure Function. Invoking the function via an HTTP GET or POST should result in a response of "Hello, {name}".  

1. Follow one of the following quickstarts to create and deploy your Azure Functions app.

    * [Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)
    * [Visual Studio](<../../02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/_index.md>)
    * [Command line](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)
    * [Maven (Java)](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)

1. When publishing your Azure Functions project, choose the function app resource that you created earlier in this tutorial.
1. Verify the function is deployed.

    >[!div class="mx-imgBorder"]
    >![Deployed function in list of functions](<../../_media/verify_deployed_function_ae6921.png>)

## Invoke the function directly

1. In order to test access to the function, you need to copy the function URL. Select the deployed function, and then select **Get Function Url**. Then click the **Copy** button to copy the URL to your clipboard.

    >[!div class="mx-imgBorder"]
    >![Copy the function URL](<../../_media/get_function_url_167715.png>)

1. Paste the URL into a web browser. When you now try to access the function app from a computer outside of your virtual network, you receive an HTTP 403 response indicating access to the app is forbidden.

## Invoke the function from the virtual network

Accessing the function via a web browser (by using the Azure Bastion service) on the configured VM on the virtual network results in success!

>[!div class="mx-imgBorder"]
>![Access the Azure Function via Azure Bastion](<../../_media/access_function_via_bastion_final_3bf740.png>)

## Clean up resources

In the preceding steps, you created Azure resources in a resource group. If you don't expect to need these resources in the future, you can delete them by deleting the resource group:

1. From the Azure portal menu or home page, select **Resource groups** > **myResourceGroup**.

1. On the **myResourceGroup** pane, make sure that the listed resources are the ones you want to delete.

1. Select **Delete resource group**. Type **myResourceGroup** in the text box to confirm, and then select **Delete**.

## Next steps

> [!div class="nextstepaction"]
> [Learn more about the networking options in Functions](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>)

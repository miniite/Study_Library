---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_run_local/09_Deploy_containers"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using Core Tools - Deploy containers

[← Deploy project files](<08_Deploy_project_files.md>) · [Work with app settings locally →](<10_Work_with_app_settings_locally.md>) · section 9/12 of [Develop Azure Functions locally by using Core Tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/12)** - Learn how to code and test Azure Functions from the command prompt or terminal on your local computer before you deploy them to run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Core Tools lets you deploy your [containerized function app](<../../08_Deployment_and_Integration/functions_create_container_registry/_index.md>) to both managed Azure Container Apps environments and Kubernetes clusters that you manage. 

**Container Apps**

Use the following [`func azurecontainerapps deploy`](<../../11_Reference/functions_core_tools_reference/14_func_azurecontainerapps_deploy.md#func-azurecontainerapps-deploy>) command to deploy an existing container image to a Container Apps environment:

```console
func azurecontainerapps deploy --name <APP_NAME> --environment <ENVIRONMENT_NAME> --storage-account <STORAGE_CONNECTION> --resource-group <RESOURCE_GROUP> --image-name <IMAGE_NAME> [--registry-password] [--registry-server] [--registry-username]

```

When you deploy to an Azure Container Apps environment, the following considerations apply:

+ The environment and storage account must already exist. The storage account connection string you provide is used by the deployed function app.

+ You don't need to create a separate function app resource when deploying to Container Apps.   

+ Storage connection strings and other service credentials are important secrets. Make sure to securely store any script files using `func azurecontainerapps deploy` and don't store them in any publicly accessible source control systems. You can [encrypt the *local.settings.json* file](#encrypt-the-local-settings-file) for added security.

For more information, see [Azure Container Apps hosting of Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-functions/functions-container-apps-hosting). 

**Kubernetes cluster**

The following [`func kubernetes deploy`](<../../11_Reference/functions_core_tools_reference/21_func_kubernetes_deploy.md#func-kubernetes-deploy>) command uses the Dockerfile to generate a container in the specified registry and deploy it to the default Kubernetes cluster. 

```console
func kubernetes deploy --name <DEPLOYMENT_NAME> --registry <REGISTRY_USERNAME> 
```

Azure Functions on Kubernetes using KEDA is an open-source effort that you can use free of cost. Best-effort support is provided by contributors and from the community. To learn more, see [Deploying a function app to Kubernetes](<../../08_Deployment_and_Integration/functions_kubernetes_keda.md#deploying-a-function-app-to-kubernetes>). 

---

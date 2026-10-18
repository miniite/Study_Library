---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr/09_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Extension for Azure Functions - Troubleshooting

[← Try out the Dapr Extension for Azure Functions](<08_Try_out_the_Dapr_Extension_for_Azu.md>) · [overview ↑](<_index.md>) · section 9/9 of [Dapr Extension for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn to use the Dapr triggers and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to troubleshoot issues that can occur when using the Dapr extension for Azure Functions.

### Ensure Dapr is enabled in your environment

If you're using Dapr bindings and triggers in Azure Functions, and Dapr isn't enabled in your environment, you might receive the error message: `Dapr sidecar isn't present. Please see (https://aka.ms/azure-functions-dapr-sidecar-missing) for more information.` To enable Dapr in your environment:

- If your Azure Function is deployed in Azure Container Apps, refer to [Dapr enablement instructions for the Dapr extension for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-functions/functions-bindings-dapr#dapr-enablement).

- If your Azure Function is deployed in Kubernetes, verify that your [deployment's YAML configuration](https://github.com/azure/azure-functions-dapr-extension/blob/master/deploy/kubernetes/kubernetes-deployment.md#sample-kubernetes-deployment) has the following annotations: 

    ```YAML
    annotations:
      ...
      dapr.io/enabled: "true"
      dapr.io/app-id: "functionapp"
      # You should only set app-port if you are using a Dapr trigger in your code.
      dapr.io/app-port: "<DAPR_APP_PORT>"
      ...
    ```

- If you're running your Azure Function locally, run the following command to ensure you're [running the function app with Dapr](https://github.com/azure/azure-functions-dapr-extension/tree/master/samples/python-v2-azurefunction#step-2---run-function-app-with-dapr):

    ```bash
    dapr run --app-id functionapp --app-port <DAPR_APP_PORT>  --components-path <COMPONENTS_PATH> -- func host start 
    ```

### Verify app-port value in Dapr configuration

The Dapr extension for Azure Functions starts an HTTP server on port `3001` by default. You can configure this port using the [`DAPR_APP_PORT` environment variable](https://docs.dapr.io/reference/environment/).

If you provide an incorrect app port value when running an Azure Functions app, you might receive the error message: `The Dapr sidecar is configured to listen on port {portInt}, but the app server is running on port {appPort}. This may cause unexpected behavior. For more information, visit [this link](https://aka.ms/azfunc-dapr-app-config-error).` To resolve this error message:

1. In your container app's Dapr settings:

   - If you're using a Dapr trigger in your code, verify that the app port is set to `3001` or to the value of the `DAPR_APP_PORT` environment variable.

   - If you're _not_ using a Dapr trigger in your code, verify that the app port is _not_ set. It should be empty.

1. Verify that you provide the correct app port value in the Dapr configuration.

   - If you're using Azure Container Apps, specify the app port in Bicep:

      ```bash
      DaprConfig: {
        ...
        appPort: <DAPR_APP_PORT>
        ...
      }
      ```

   - If you're using a Kubernetes environment, set the `dapr.io/app-port` annotation:

      ```
      annotations:
        ...
        dapr.io/app-port: "<DAPR_APP_PORT>"
        ...
      ```

   - If you're developing locally, verify you set `--app-port` when running the function app with Dapr:

      ```
      dapr run --app-id functionapp --app-port <DAPR_APP_PORT> --components-path <COMPONENTS_PATH> -- func host start 
      ```

## Next steps

[Learn more about Dapr.](https://docs.dapr.io/)

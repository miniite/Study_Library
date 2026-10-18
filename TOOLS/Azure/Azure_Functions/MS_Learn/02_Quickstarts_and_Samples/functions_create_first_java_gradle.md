---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_first_java_gradle"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-java-gradle"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Java and Gradle to create and publish a function to Azure

**Learn page** · `quickstart` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-java-gradle)

<!-- explainer:start -->
> **From Microsoft Learn** - Create and publish an HTTP-triggered function to Azure with Java and Gradle.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-java-gradle](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-java-gradle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows you how to build and publish a Java function project to Azure Functions with the Gradle command-line tool. When you're done, your function code runs in Azure in a [serverless hosting plan](<../06_Hosting_Scale_and_Networking/consumption_plan.md>) and is triggered by an HTTP request. 

> **Note**
> If Gradle is not your preferred development tool, check out our similar tutorials for Java developers using [Maven](<how_to_create_function_azure_cli/_index.md>), [IntelliJ IDEA](https://learn.microsoft.com/en-us/azure/developer/java/toolkit-for-intellij/quickstart-functions) and [VS Code](<how_to_create_function_vs_code/_index.md>).

## Prerequisites

To develop functions using Java, you must have the following installed:

- [Java Developer Kit](https://learn.microsoft.com/en-us/azure/developer/java/fundamentals/java-support-on-azure), version 8, 11, 17 or 21. (Java 21 is currently supported on Linux only)
- [Azure CLI]
- [Azure Functions Core Tools](<../04_Languages_and_Development/functions_run_local/_index.md>) version 2.6.666 or above
- [Gradle](https://gradle.org/), version 6.8 and above

You also need an active Azure subscription. 

> **Important**
> The JAVA_HOME environment variable must be set to the install location of the JDK to complete this quickstart.

## Prepare a Functions project

Use the following command to clone the sample project:

```bash
git clone https://github.com/Azure-Samples/azure-functions-samples-java.git
cd azure-functions-samples-java/triggers-bindings
```

Open `build.gradle` and change the `appName` in the following section to a unique name to avoid domain name conflict when deploying to Azure. 

```gradle
azurefunctions {
    resourceGroup = 'java-functions-group'
    appName = 'azure-functions-sample-demo'
    pricingTier = 'Consumption'
    region = 'westus'
    runtime {
      os = 'windows'
    }
    localDebug = "transport=dt_socket,server=y,suspend=n,address=5005"
}
```

Open the new Function.java file from the *src/main/java* path in a text editor and review the generated code. This code is an [HTTP triggered](<../05_Triggers_and_Bindings/functions_bindings_http_webhook.md>) function that echoes the body of the request. 

## Run the function locally

Run the following command to build then run the function project:

```bash
gradle jar --info
gradle azureFunctionsRun
```
You see output like the following from Azure Functions Core Tools when you run the project locally:

<pre>
...

Now listening on: http://0.0.0.0:7071
Application started. Press Ctrl+C to shut down.

Http Functions:

    HttpExample: [GET,POST] http://localhost:7071/api/HttpExample
...
</pre>

Trigger the function from the command line using the following cURL command in a new terminal window:

```bash
curl -w "\n" http://localhost:7071/api/HttpExample --data AzureFunctions
```

The expected output is the following:

<pre>
Hello, AzureFunctions
</pre>

> **Note**
> If you set authLevel to `FUNCTION` or `ADMIN`, the [access key](<../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>) isn't required when running locally.  

Use `Ctrl+C` in the terminal to stop the function code.

## Deploy the function to Azure

A function app and related resources are created in Azure when you first deploy your function app. Before you can deploy, use the [az login](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli) Azure CLI command to sign in to your Azure subscription. 

```azurecli
az login
```

> **Tip**
> If your account can access multiple subscriptions, use [az account set](https://learn.microsoft.com/en-us/cli/azure/account#az-account-set) to set the default subscription for this session. 

Use the following command to deploy your project to a new function app. 

```bash
gradle azureFunctionsDeploy
```

This creates the following resources in Azure, based on the values in the build.gradle file:

+ Resource group. Named with the _resourceGroup_ you supplied.
+ Storage account. Required by Functions. The name is generated randomly based on Storage account name requirements.
+ App Service plan. Serverless Consumption plan hosting for your function app in the specified _region_. The name is generated randomly.
+ Function app. A function app is the deployment and execution unit for your functions. The name is your _appName_, appended with a randomly generated number. 

The deployment also packages the project files and deploys them to the new function app by using [ZIP deployment](<../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>), with run-from-package mode enabled.

The authLevel for HTTP Trigger in sample project is `ANONYMOUS`, which will skip the authentication. However, if you use other authLevel like `FUNCTION` or `ADMIN`, you need to get the function key to call the function endpoint over HTTP. The easiest way to get the function key is from the [Azure portal].

## Get the HTTP trigger URL

You can get the URL required to trigger your function, with the function key, from the Azure portal. 

1. Browse to the [Azure portal], sign in, type the _appName_ of your function app into **Search** at the top of the page, and press enter.
 
1. In your function app, select **Functions**, choose your function, then click **Get Function Url** at the top right. 

    ![Copy the function URL from the Azure portal](<../_media/get_function_url_portal_cd3bf5.png>)

1. Choose **default (Function key)** and select **Copy**. 

You can now use the copied URL to access your function.

## Verify the function in Azure

To verify the function app running on Azure using `cURL`, replace the URL from the sample below with the URL that you copied from the portal.

```console
curl -w "\n" http://azure-functions-sample-demo.azurewebsites.net/api/HttpExample --data AzureFunctions
```

This sends a POST request to the function endpoint with `AzureFunctions` in the body of the request. You see the following response.

<pre>
Hello, AzureFunctions
</pre>

## Next steps

You've created a Java functions project with an HTTP triggered function, run it on your local machine, and deployed it to Azure. Now, extend your function by...

> [!div class="nextstepaction"]
> [Adding an Azure Storage queue output binding](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-java)

[Azure CLI]: /cli/azure
[Azure portal]: https://portal.azure.com

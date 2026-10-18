---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_maven_eclipse"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-eclipse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first function with Java and Eclipse

**Learn page** · `quickstart` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-eclipse)

<!-- explainer:start -->
> **From Microsoft Learn** - How-to guide to create and publish a simple HTTP triggered serverless app using Java and Eclipse to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-eclipse](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-eclipse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows you how to create a [serverless](https://azure.microsoft.com/solutions/serverless/) function project with the Eclipse IDE and Apache Maven, test and debug it, then deploy it to Azure Functions. 

## Set up your development environment

To develop a functions app with Java and Eclipse, you must have the following installed:

-  [Java Developer Kit](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-17), version 8, 11, 17 or 21. (Java 21 is currently supported only on Linux)
-  [Apache Maven](https://maven.apache.org), version 3.0 or above.
-  [Eclipse](https://www.eclipse.org/downloads/packages/), with Java and Maven support.
-  [Azure CLI](https://learn.microsoft.com/en-us/cli/azure)

> **Important**
> The JAVA_HOME environment variable must be set to the install location of the JDK to complete this quickstart.

It's highly recommended to also install [Azure Functions Core Tools, version 2](<../04_Languages_and_Development/functions_run_local/_index.md>), which provide a local environment for running and debugging Azure Functions. 

## Create a Functions project

1. In Eclipse, select the **File** menu, then select **New -&gt; Maven Project**. 
1. Accept the defaults in the **New Maven Project** dialogue and select **Next**.
1. Find and select the [azure-functions-archetype](https://mvnrepository.com/artifact/com.microsoft.azure/azure-functions-archetype) and click **Next**.
1. Be sure to fill in values for all of the fields including `resourceGroup`, `appName`, and `appRegion` (please use a different appName other than **fabrikam-function-20170920120101928**), and eventually **Finish**.
    ![Eclipse Maven create2](<../_media/functions_create_eclipse2_fbe735.png>)  

Maven creates the project files in a new folder with a name of _artifactId_. The generated code in the project is a simple [HTTP triggered](<../05_Triggers_and_Bindings/functions_bindings_http_webhook.md>) function that echoes the body of the triggering HTTP request.

## Run functions locally in the IDE

> **Note**
> [Azure Functions Core Tools, version 2](<../04_Languages_and_Development/functions_run_local/_index.md>) must be installed to run and debug functions locally.

1. Right-click on the generated project, then choose **Run As** and **Maven build**.
1. In the **Edit Configuration** dialog, Enter `package` in the **Goals**, then select **Run**. This will build and package the function code.
1. Once the build is complete, create another Run configuration as above, using `azure-functions:run` as the goal and name. Select **Run** to run the function in the IDE.

Terminate the runtime in the console window when you're done testing your function. Only one function host can be active and running locally at a time.

### Debug the function in Eclipse

In your **Run As** configuration set up in the previous step, change `azure-functions:run` to `azure-functions:run -DenableDebug` and run the updated configuration to start the function app in debug mode.

Select the **Run** menu and open **Debug Configurations**. Choose **Remote Java Application** and create a new one. Give your configuration a name and fill in the settings. The port should be consistent with the debug port opened by function host, which by default is `5005`. After setup, click on `Debug` to start debugging.

![Debug functions in Eclipse](<../_media/debug_configuration_eclipse_40f89b.png>)

Set breakpoints and inspect objects in your function using the IDE. When finished, stop the debugger and the running function host. Only one function host can be active and running locally at a time.

## Deploy the function to Azure

The deploy process to Azure Functions uses account credentials from the Azure CLI. [Log in with the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli) before continuing using your computer's command prompt.

```azurecli
az login
```

Deploy your code into a new Function app using the `azure-functions:deploy` Maven goal in a new **Run As** configuration.

When the deploy is complete, you see the URL you can use to access your Azure function app:

```output
[INFO] Successfully deployed Function App with package.
[INFO] Deleting deployment package from Azure Storage...
[INFO] Successfully deleted deployment package fabrikam-function-20170920120101928.20170920143621915.zip
[INFO] Successfully deployed Function App at https://fabrikam-function-20170920120101928.azurewebsites.net
[INFO] ------------------------------------------------------------------------
```

## Next steps

- Review the  [Java Functions developer guide](<../04_Languages_and_Development/functions_reference_java/_index.md>) for more information on developing Java functions.
- Add additional functions with different triggers to your project using the `azure-functions:add` Maven target.

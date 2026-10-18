---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/how_to_create_function_azure_cli/03_Create_a_local_code_project_and_fu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create a function in Azure from the command line - Create a local code project and function

[← Install the Azure Functions Core Tools](<02_Install_the_Azure_Functions_Core_T.md>) · [Create and build your function →](<04_Create_and_build_your_function.md>) · section 3/12 of [Quickstart: Create a function in Azure from the command line](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/12)** - Learn how to use command line tools, such as Azure Functions Core Tools, to create a function code project, create Azure resources, and publish function code to run in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli](https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Functions, your code project is an app that contains one or more individual functions that each respond to a specific trigger. All functions in a project share the same configurations and are deployed as a unit to Azure. In this section, you create a code project that contains a single function.
1. Run the [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command to create a Go functions project:

    ```console
    func init MyGoFunctionApp --worker-runtime go
    ```

    This command creates a project folder named `MyGoFunctionApp` that includes the following files:

    | File | Description |
    | --- | --- |
    | `host.json` | Host configuration for the function app. |
    | `local.settings.json` | Settings used when running locally. |
    | `main.go` | Entry point with a sample HTTP-triggered function. |
    | `go.mod` | Go module file for dependency management. |
    | `go.sum` | Go module checksum file. |

1. Navigate to the project folder:

    ```console
    cd MyGoFunctionApp
    ```

1. Open `main.go` to review the generated code. It contains a sample HTTP-triggered function:

    ```go
    package main

    import (
        "log"
        "net/http"

        "github.com/azure/azure-functions-golang-worker/sdk"
        "github.com/azure/azure-functions-golang-worker/worker"
    )

    // HTTPTriggerHandler handles standard HTTP requests
    func HTTPTriggerHandler(w http.ResponseWriter, r *http.Request) {
        log.Printf("Processing HTTP Trigger for %s", r.URL.Path)
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("Hello from Go Worker!"))
    }

    func main() {
        app := sdk.FunctionApp()
        app.HTTP("hello", HTTPTriggerHandler,
            sdk.WithMethods("GET", "POST"),
            sdk.WithAuth("anonymous"),
        )
        worker.Start(app)
    }
    ```

    Go functions use the standard `net/http` types (`http.ResponseWriter` and `*http.Request`) for HTTP triggers. Functions are registered in `main()` by using the Go worker SDK and functional options, and no `function.json` files are needed.
1. In a terminal or command prompt, run this [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command to create a function app project in the current folder:  
 
    ```console
    func init --worker-runtime dotnet-isolated 
    ```

1. In a terminal or command prompt, run this [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command to create a function app project in the current folder:  
 
    ```console
    func init --worker-runtime node --language javascript 
    ```

1. In a terminal or command prompt, run this [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command to create a function app project in the current folder:  
 
    ```console
    func init --worker-runtime powershell 
    ```

1. In a terminal or command prompt, run this [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command to create a function app project in the current folder:  
 
    ```console
    func init --worker-runtime python 
    ```

 1. In a terminal or command prompt, run this [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command to create a function app project in the current folder:  
 
    ```console
    func init --worker-runtime node --language typescript 
    ```

 1. In a terminal or command prompt, run this [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command to create a function app project in the current folder:  
 
    ```console
    func init --worker-runtime custom 
    ```

  
1. In an empty folder, run this `mvn` command to generate the code project from an Azure Functions [Maven archetype](https://maven.apache.org/guides/introduction/introduction-to-archetypes.html):

    ### [Bash](#tab/bash)
    
    ```bash
    mvn archetype:generate -DarchetypeGroupId=com.microsoft.azure -DarchetypeArtifactId=azure-functions-archetype -DjavaVersion=17
    ```
    
    ### [PowerShell](#tab/powershell)
    
    ```powershell
    mvn archetype:generate "-DarchetypeGroupId=com.microsoft.azure" "-DarchetypeArtifactId=azure-functions-archetype" "-DjavaVersion=17" 
    ```
    
    ### [Cmd](#tab/cmd)
    
    ```cmd
    mvn archetype:generate "-DarchetypeGroupId=com.microsoft.azure" "-DarchetypeArtifactId=azure-functions-archetype" "-DjavaVersion=17"
    ```
    
    ---

    > **Important**
    > + Use `-DjavaVersion=11` if you want your functions to run on Java 11. To learn more, see [Java versions](<../../04_Languages_and_Development/functions_reference_java/04_Java_versions.md#java-versions>). 
    > + Set the `JAVA_HOME` environment variable to the install location of the correct version of the JDK to complete this article.

2. Maven asks you for values needed to finish generating the project on deployment.   
    Provide the following values when prompted:

    | Prompt | Value | Description |
    | ------ | ----- | ----------- |
    | **groupId** | `com.fabrikam` | A value that uniquely identifies your project across all projects, following the [package naming rules](https://docs.oracle.com/javase/specs/jls/se6/html/packages.html#7.7) for Java. |
    | **artifactId** | `fabrikam-functions` | A value that is the name of the jar, without a version number. |
    | **version** | `1.0-SNAPSHOT` | Choose the default value. |
    | **package** | `com.fabrikam` | A value that is the Java package for the generated function code. Use the default. |

3. Type `Y` or press Enter to confirm.

    Maven creates the project files in a new folder with a name of _artifactId_, which in this example is `fabrikam-functions`. 
 
4. Navigate into the project folder:

    ```console
    cd fabrikam-functions
    ```

    You can review the template-generated code for your new HTTP trigger function in _Function.java_ in the _\src\main\java\com\fabrikam_ project directory.
2. Use this [`func new`](<../../11_Reference/functions_core_tools_reference/02_func_new.md#func-new>) command to add a function to your project:

    ```console
    func new --name HttpExample --template "HTTP trigger" --authlevel "function"
    ```

    A new code file is added to your project. In this case, the `--name` argument is the unique name of your function (`HttpExample`) and the `--template` argument specifies an HTTP trigger. 

The project root folder contains various files for the project, including configurations files named [local.settings.json](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>) and [host.json](<../../11_Reference/functions_host_json/_index.md>). Because _local.settings.json_ can contain secrets downloaded from Azure, the file is excluded from source control by default in the _.gitignore_ file.

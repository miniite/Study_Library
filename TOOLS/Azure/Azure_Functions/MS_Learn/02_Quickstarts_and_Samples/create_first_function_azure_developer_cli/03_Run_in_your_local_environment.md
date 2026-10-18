---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/03_Run_in_your_local_environment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-azure-developer-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build a scalable web API using Azure Functions - Run in your local environment

[← Initialize the project](<02_Initialize_the_project.md>) · [Review the code (optional) →](<04_Review_the_code_optional.md>) · section 3/6 of [Quickstart: Build a scalable web API using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a scalable web API project to a Flex Consumption plan on Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-azure-developer-cli](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-azure-developer-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Run this command from your app folder in a terminal or command prompt:

    ::: zone pivot="programming-language-csharp, programming-language-powershell,programming-language-python" 
    ```console
    func start
    ``` 
    ::: zone-end  
    ::: zone pivot="programming-language-java"  
    ```console
    mvn clean package
    mvn azure-functions:run
    ```
    ::: zone-end  
    ::: zone pivot="programming-language-javascript"  
    ```console
    npm install
    func start  
    ```
    ::: zone-end  
    ::: zone pivot="programming-language-typescript"  
    ```console
    npm install
    npm start  
    ```
    ::: zone-end  

    When the Functions host starts in your local project folder, it writes the URL endpoints of your HTTP triggered functions to the terminal output. 

    >**Note**
    > Because access key authorization isn't enforced when running locally, the function URL returned doesn't include the access key value and you don't need it to call your function. 

1. In your browser, go to the `httpget` endpoint, which should look like this URL:

    <http://localhost:7071/api/httpget>

1. From a new terminal or command prompt window, run this `curl` command to send a POST request with a JSON payload to the `httppost` endpoint: 
    ::: zone pivot="programming-language-csharp, programming-language-powershell,programming-language-python" 
    ```console
    curl -i http://localhost:7071/api/httppost -H "Content-Type: text/json" -d @testdata.json
    ```
    ::: zone-end  
    ::: zone pivot="programming-language-javascript,programming-language-typescript" 
    ```console
    curl -i http://localhost:7071/api/httppost -H "Content-Type: text/json" -d "@src/functions/testdata.json"
    ```
    ::: zone-end  
    This command reads JSON payload data from the `testdata.json` project file. You can find examples of both HTTP requests in the `test.http` project file. 

1. When you're done, press Ctrl+C in the terminal window to stop the `func.exe` host process.
5. Run `deactivate` to shut down the virtual environment.

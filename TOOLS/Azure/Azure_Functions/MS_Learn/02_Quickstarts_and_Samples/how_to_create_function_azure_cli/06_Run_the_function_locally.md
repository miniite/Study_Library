---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/how_to_create_function_azure_cli/06_Run_the_function_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create a function in Azure from the command line - Run the function locally

[← Configure your function app](<05_Configure_your_function_app.md>) · [Create supporting Azure resources for your function →](<07_Create_supporting_Azure_resources.md>) · section 6/12 of [Quickstart: Create a function in Azure from the command line](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/12)** - Learn how to use command line tools, such as Azure Functions Core Tools, to create a function code project, create Azure resources, and publish function code to run in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli](https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Verify your new function by running the project locally and calling the function endpoint. 

1. Use this command to start the local Azure Functions runtime host in the root of the project folder: 
    ::: zone pivot="programming-language-csharp,programming-language-javascript,programming-language-powershell,programming-language-python,programming-language-go,programming-language-other"
    ```console
    func start  
    ```
    ::: zone-end  
    ::: zone pivot="programming-language-typescript"  
    ```console
    npm install
    npm start
    ```
    ::: zone-end  
    ::: zone pivot="programming-language-java"  
    ```console
    mvn clean package  
    mvn azure-functions:run
    ```
    ::: zone-end  

    ::: zone pivot="programming-language-csharp,programming-language-javascript,programming-language-typescript,programming-language-powershell,programming-language-python,programming-language-java,programming-language-other"  
    Toward the end of the output, the following lines appear:

    <pre>
    ...

    Now listening on: http://0.0.0.0:7071
    Application started. Press Ctrl+C to shut down.

    Http Functions:

            HttpExample: [GET,POST] http://localhost:7071/api/HttpExample
    ...

    </pre>

    ::: zone-end  
    ::: zone pivot="programming-language-go"
    Toward the end of the output, the HTTP endpoint for your function is displayed:

    <pre>
    Functions:

            hello: [GET,POST] http://localhost:7071/api/hello
    </pre>

    ::: zone-end

2. Call the function endpoint to verify it works:

    ::: zone pivot="programming-language-csharp,programming-language-javascript,programming-language-typescript,programming-language-powershell,programming-language-python,programming-language-java,programming-language-other"
    Copy the URL of your `HttpExample` function from this output to a browser and browse to the function URL. You should receive a success response with a "hello world" message.

    >**Note**
    > Because access key authorization isn't enforced when running locally, the function URL returned doesn't include the access key value and you don't need it to call your function. 
    ::: zone-end
    ::: zone pivot="programming-language-go"
    With the function running locally, open a browser and navigate to the following URL:

    ```
    http://localhost:7071/api/hello
    ```

    You should see the following response:

    ```output
    Hello from Go Worker!
    ```
    ::: zone-end

3. When you're done, use **Ctrl**+**C** and choose `y` to stop the functions host.

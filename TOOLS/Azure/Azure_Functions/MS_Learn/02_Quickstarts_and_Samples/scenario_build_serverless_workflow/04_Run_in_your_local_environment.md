---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_build_serverless_workflow/04_Run_in_your_local_environment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build a serverless workflow using Durable Functions - Run in your local environment

[← Provision Azure resources](<03_Provision_Azure_resources.md>) · [Review the code (optional) →](<05_Review_the_code_optional.md>) · section 4/6 of [Quickstart: Build a serverless workflow using Durable Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a Durable Functions project to a Flex Consumption plan on Azure Functions. The project demonstrates the fan-out/fan-in pattern.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In your original terminal, go to the `fanoutfanin` app folder and start the Functions host:

    ```console
    cd fanoutfanin
    func start
    ```

    When the Functions host starts in your local project folder, it writes the local URL endpoints of your HTTP triggered functions to the terminal output. 

    >**Note**
    >Because access key authorization isn't enforced when running locally, you don't need an access key to call your function. 

1. In your browser, make a GET request to the endpoint that starts the orchestration:

    <http://localhost:7071/api/FetchOrchestration_HttpStart>

    This request starts a new orchestration instance. The orchestration fans out to several activities to fetch the titles of Microsoft Learn articles in parallel. When the activities finish, the orchestration fans back in and returns the titles as a formatted string.    
1. In your original terminal, go to the `src` app folder, create and activate a virtual environment, install dependencies, and start the Functions host:

    ```console
    cd src
    ```

    The way that you create and activate your virtual environment (named `.venv`) depends on your terminal:

    ### [Linux/macOS](#tab/linux)

    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    func start
    ```

    ### [Windows (bash)](#tab/windows-bash)

    ```bash
    py -m venv .venv
    source .venv/scripts/activate
    pip install -r requirements.txt
    func start
    ```

    ### [Windows (Cmd)](#tab/windows-cmd)

    ```shell
    py -m venv .venv
    .venv\scripts\activate
    pip install -r requirements.txt
    func start
    ```

    ---

    When the Functions host starts in your local project folder, it writes the local URL endpoints of your HTTP triggered functions to the terminal output. 

    >**Note**
    >Because access key authorization isn't enforced when running locally, you don't need an access key to call your function. 

1. In your browser, make a GET request to the HTTP start endpoint:

    <http://localhost:7071/api/orchestrators/fetch_orchestration>

    This request starts a new orchestration instance. The orchestration fans out to several activities to fetch the titles of Microsoft Learn articles in parallel. When the activities finish, the orchestration fans back in and returns the titles as a formatted string.  
1. In your original terminal, go to the `src` app folder, install dependencies, build the project, and start the Functions host:

    ```console
    cd src
    npm install
    npm run build
    func start
    ```

    When the Functions host starts in your local project folder, it writes the local URL endpoints of your HTTP triggered functions to the terminal output. 

    >**Note**
    >Because access key authorization isn't enforced when running locally, you don't need an access key to call your function. 

1. In your browser, make a GET request to the HTTP start endpoint:

    <http://localhost:7071/api/orchestrators/fetchOrchestration>

    This request starts a new orchestration instance. The orchestration fans out to several activities to fetch the titles of Microsoft Learn articles in parallel. When the activities finish, the orchestration fans back in and returns the titles as a formatted string.
1. In your original terminal, build the project and then start the Functions host from the build output folder:

    ```console
    mvn clean package
    cd target/azure-functions/durable-functions-quickstart
    func start
    ```

    When the Functions host starts in your local project folder, it writes the local URL endpoints of your HTTP triggered functions to the terminal output. 

    >**Note**
    >Because access key authorization isn't enforced when running locally, you don't need an access key to call your function. 

1. In your browser, make a GET request to the endpoint that starts the orchestration:

    <http://localhost:7071/api/FetchOrchestration_HttpStart>

    This request starts a new orchestration instance. The orchestration fans out to several activities to fetch the titles of Microsoft Learn articles in parallel. When the activities finish, the orchestration fans back in and returns the titles as a formatted string.    
1. In your original terminal, go to the `src` app folder, install dependencies, and start the Functions host:

    ```console
    cd src
    npm install
    func start
    ```

    When the Functions host starts in your local project folder, it writes the local URL endpoints of your HTTP triggered functions to the terminal output. 

    >**Note**
    >Because access key authorization isn't enforced when running locally, you don't need an access key to call your function. 

1. In your browser, make a GET request to the endpoint that starts the orchestration:

    <http://localhost:7071/api/FetchOrchestration_HttpStart>

    This request starts a new orchestration instance. The orchestration fans out to several activities to fetch the titles of Microsoft Learn articles in parallel. When the activities finish, the orchestration fans back in and returns the titles as a formatted string.    
1. In your original terminal, go to the `src` app folder and start the Functions host:

    ```console
    cd src
    func start
    ```

    When the Functions host starts in your local project folder, it writes the local URL endpoints of your HTTP triggered functions to the terminal output. 

    >**Note**
    >Because access key authorization isn't enforced when running locally, you don't need an access key to call your function. 

1. In your browser, make a GET request to the endpoint that starts the orchestration:

    <http://localhost:7071/api/FetchOrchestration_HttpStart>

    This request starts a new orchestration instance. The orchestration fans out to several activities to fetch the titles of Microsoft Learn articles in parallel. When the activities finish, the orchestration fans back in and returns the titles as a formatted string.    

3. The HTTP endpoint returns a JSON response with several URLs. The `statusQueryGetUri` endpoint provides the orchestration status.

4. Copy the `statusQueryGetUri` value and paste it into your browser or HTTP test tool to check the status of the orchestration. When the orchestration completes, you see the fetched article titles in the response.

5. When you're done, press Ctrl+C in the terminal window to stop the `func` host process.

6. Run `deactivate` to shut down the virtual environment.

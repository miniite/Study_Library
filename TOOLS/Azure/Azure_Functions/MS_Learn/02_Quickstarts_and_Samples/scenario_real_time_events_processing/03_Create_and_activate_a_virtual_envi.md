---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_real_time_events_processing/03_Create_and_activate_a_virtual_envi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-real-time-events-processing"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Process real-time events by using Azure Functions - Create and activate a virtual environment

[← Initialize the project](<02_Initialize_the_project.md>) · [Create Azure resources →](<04_Create_Azure_resources.md>) · section 3/6 of [Quickstart: Process real-time events by using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a real-time event processing project to a Flex Consumption plan on Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-real-time-events-processing](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-real-time-events-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the root folder, run these commands to create and activate a virtual environment named `.venv`:

**Linux/macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

If Python doesn't install the venv package on your Linux distribution, run the following command:

```bash
sudo apt-get install python3-venv
```

**Windows (bash)**

```bash
py -m venv .venv
source .venv/scripts/activate
```

**Windows (Cmd)**

```shell
py -m venv .venv
.venv\scripts\activate
```

---

In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
```console
azd init --template functions-quickstart-java-azd-eventhub -e eventhub-java
```

This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-java-azd-eventhub) and initializes the project in the current folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure.
In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
```console
azd init --template functions-quickstart-javascript-azd-eventhub -e eventhub-js
```

This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-eventhub) and initializes the project in the current folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure.
In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
```console
azd init --template functions-quickstart-powershell-azd-eventhub -e eventhub-ps
```

This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-eventhub) and initializes the project in the current folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure.

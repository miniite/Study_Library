---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/machine_learning_pytorch"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/machine-learning-pytorch"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Deploy a pre-trained image classification model to Azure Functions with PyTorch

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/machine-learning-pytorch)

<!-- explainer:start -->
> **From Microsoft Learn** - Use a pre-trained ResNet 18 deep neural network from PyTorch with Azure Functions to assign 1 of 1000 ImageNet labels to an image.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/machine-learning-pytorch](https://learn.microsoft.com/en-us/azure/azure-functions/machine-learning-pytorch); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you learn how to use Python, PyTorch, and Azure Functions to load a pre-trained model for classifying an image based on its contents. Because you do all work locally and create no Azure resources in the cloud, there's no cost to complete this tutorial.

> [!div class="checklist"]
> * Initialize a local environment for developing Azure Functions in Python.
> * Import a pre-trained PyTorch machine learning model into a function app.
> * Build a serverless HTTP API for classifying an image as one of 1000 ImageNet [classes](https://gist.github.com/yrevar/942d3a0ac09ec9e5eb3a).
> * Consume the API from a web app.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create a local functions project](<02_Create_a_local_functions_project.md>)
3. [Import the PyTorch model and add helper code](<03_Import_the_PyTorch_model_and_add_h.md>)
4. [Update the function to run predictions](<04_Update_the_function_to_run_predict.md>)

---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_cnn_mnist"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Image classification using convolutional neural networks

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist)

<!-- explainer:start -->
> **From Microsoft Learn** - Train a Convolutional Neural Network (CNN) for image classification using PyTorch and the MNIST dataset on Databricks AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-cnn-mnist.html)

Train a [Convolutional Neural Network (CNN)](https://en.wikipedia.org/wiki/Convolutional_neural_network) for image classification on AI Runtime using [PyTorch](https://pytorch.org/) and the [MNIST dataset](http://yann.lecun.com/exdb/mnist/). MNIST contains 70,000 grayscale images of handwritten digits (0-9), making it ideal for learning image classification techniques.

You'll learn how to:

- Connect your notebook to serverless GPU compute with an A10G GPU
- Define a simple convolutional neural network architecture
- Train the model on a single GPU and log metrics to [MLflow](<../mlflow/_index.md>)
- Save model checkpoints to a Unity Catalog Volume
- Load and evaluate the trained model

Note

This example requires the Databricks AI environment version 5 or above.

## Sections (read in order)

1. [Connect to serverless GPU compute + Configure checkpoint storage location](<01_Connect_to_serverless_GPU_compute.md>)
2. [Define the convolutional neural network](<02_Define_the_convolutional_neural_ne.md>)
3. [Train the model on a single GPU](<03_Train_the_model_on_a_single_GPU.md>)
4. [Load and evaluate the trained model](<04_Load_and_evaluate_the_trained_mode.md>)

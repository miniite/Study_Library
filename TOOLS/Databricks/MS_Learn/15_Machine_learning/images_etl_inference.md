---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/images_etl_inference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/reference-solutions/images-etl-inference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reference solution for image applications

**Learn page** · `reference-architecture` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/reference-solutions/images-etl-inference)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to do distributed image model inference from reference solution notebooks using pandas UDF, PyTorch, and TensorFlow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/reference-solutions/images-etl-inference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/reference-solutions/images-etl-inference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Learn how to do distributed image model inference from reference solution notebooks using pandas UDF, PyTorch, and TensorFlow in a common configuration shared by many real-world image applications. This configuration assumes that you store many images in an object store and optionally have continuously arriving new images.

## Workflow for image model inferencing

Suppose you have several trained deep learning (DL) models for image classification and object detection—for example, MobileNetV2 for
detecting human objects in user-uploaded photos to help protect privacy—and you want to apply these DL models to the stored images.

You might re-train the models and update previously computed predictions.
However, it is both I/O-heavy and compute-heavy to load many images and apply DL models.
Fortunately, the inference workload is embarrassingly parallel and in theory can be distributed easily.
This guide walks you through a practical solution that contains two major stages:

1. ETL images into a Delta table using Auto Loader
2. Perform distributed inference using pandas UDF

## ETL images into a Delta table using Auto Loader

For image applications, including training and inference tasks, Databricks recommends that you ETL images into a Delta table with the [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/). The Auto Loader helps data management and automatically handles continuously arriving new images.

#### ETL image dataset into a Delta table notebook

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/dist-img-infer-1-etl.html)

## Perform distributed inference using pandas UDF

The following notebooks use PyTorch and TensorFlow tf.Keras to demonstrate the reference solution.

#### Distributed inference via Pytorch and pandas UDF notebook

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/dist-img-infer-2-pandas-udf.html)

#### Distributed inference via Keras and pandas UDF notebook

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/dist-img-infer-3-keras-udf.html)

## Limitations: Image file sizes

For large image files (average image size greater than 100 MB), Databricks recommends using the Delta table only to manage the metadata (list of file names) and loading the images from the object store using their paths when needed.

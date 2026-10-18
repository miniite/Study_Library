---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_debug/03_Debug_after_container_build_failur"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-debug"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debugging guide for Model Serving - Debug after container build failure

[← Debug after container build succeeds](<02_Debug_after_container_build_succee.md>) · [overview ↑](<_index.md>) · section 3/3 of [Debugging guide for Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to debug and resolve common issues for Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-debug](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-debug); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section details issues that might occur when your build fails.

### `OSError: [Errno 28] No space left on device`

The `No space left` error can be due to too many large artifacts being logged alongside the model unnecessarily. Check in MLflow that extraneous artifacts are not logged alongside the model and try to redeploy the slimmed down package.

### Azure Firewall issues with serving models from Unity Catalog

You might see the error: `Build could not start due to an internal error. If you are serving a model from UC and Azure Firewall is enabled, this is not supported by default.`.

Reach out to your Databricks account team to help resolve.

### Build failure due to lack of GPU availability

Due to restrictions in GPU supply and availability, your GPU build may fail with this error: `Build could not start due to an internal error - please contact your Databricks representative.`.

Reach out to your Databricks account team to help resolve. Depending on region availability, the team can provision more GPU resources.

### Installed library package versions

Databricks recommends that you define all important libraries as model dependencies to ensure consistent and reproducible model behavior across environments. In the build logs you can confirm the package versions that are installed correctly.

- For MLflow versions, if you do not have a version specified, Model Serving uses the latest version.
- For custom GPU serving, Model Serving installs the recommended versions of `cuda` and `cuDNN` according to public PyTorch and Tensorflow documentation.

### Log models that require `flash-attn`

If you are logging a model that requires `flash-attn`, Databricks recommends using a custom wheel version of `flash-attn`. Otherwise, build errors such as `ModuleNotFoundError: No module named 'torch'` can result.

To use a custom wheel version of `flash-attn`, specify all pip requirements as a list and pass it as a parameter into your `mlflow.transformers.log_model` function. You must also specify the pytorch, torch, and torchvision versions that are compatible with the CUDA version specified in your `flash attn` wheel.

For example, Databricks recommends using the following versions and wheels for CUDA 11.8:

- [Pytorch](https://download.pytorch.org/whl/cu118)
- Torch 2.0.1+cu118
- Torchvision 0.15.2+cu118
- [Flash-Attn](https://github.com/Dao-AILab/flash-attention/releases/download/v2.5.8/flash_attn-2.5.8+cu118torch2.0cxx11abiFALSE-cp311-cp311-linux_x86_64.whl)

```python
logged_model=mlflow.transformers.log_model(
transformers_model=test_pipeline,
       artifact_path="artifact_path",
       pip_requirements=["--extra-index-url https://download.pytorch.org/whl/cu118", "mlflow==2.13.1", "setuptools<70.0.0", "torch==2.0.1+cu118", "accelerate==0.31.0", "astunparse==1.6.3", "bcrypt==3.2.0", "boto3==1.34.39", "configparser==5.2.0", "defusedxml==0.7.1", "dill==0.3.6", "google-cloud-storage==2.10.0", "ipython==8.15.0", "lz4==4.3.2", "nvidia-ml-py==12.555.43", "optree==0.12.1", "pandas==1.5.3", "pyopenssl==23.2.0", "pytesseract==0.3.10", "scikit-learn==1.3.0", "sentencepiece==0.1.99", "torchvision==0.15.2+cu118", "transformers==4.41.2", "https://github.com/Dao-AILab/flash-attention/releases/download/v2.5.8/flash_attn-2.5.8+cu118torch2.0cxx11abiFALSE-cp311-cp311-linux_x86_64.whl"],
       input_example=input_example,
       registered_model_name=registered_model_name)
```

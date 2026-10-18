---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/docker_images/02_Use_a_Docker_image_in_a_workload"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use custom Docker images with AI Runtime - Use a Docker image in a workload

[← Prerequisites](<01_Prerequisites.md>) · [Examples →](<03_Examples.md>) · section 2/5 of [Use custom Docker images with AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Push a custom Docker image to Artifact Registry and use its Unity Catalog name in an AI Runtime workload submitted with the Databricks CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Specify the image's Unity Catalog name in your workload YAML under `environment.unity_catalog_image`:

```yaml
experiment_name: my-dcs-training
environment:
  unity_catalog_image: main.ml.training:v1
compute:
  num_accelerators: 1
  accelerator_type: GPU_1xA10
command: python /app/train.py
```

This example runs `train.py` from `/app` in the image. To upload application code separately without rebuilding the image, see [Run uploaded application code](#uploaded-code).

When bringing your own Docker image, `environment.dependencies` and `environment.version` are not supported. Specifying `environment.unity_catalog_image` with either field triggers an error. If you have additional dependencies, install the packages in the Dockerfile instead.

Submit the workload:

```shell
databricks air run -f workload.yaml -p my-databricks-profile
```

The profile must authenticate to the same workspace where the image is stored.

## Environment variables injected into your container

AI Runtime injects the following environment variables into every container at runtime:

- `CODE_SOURCE_PATH`: path to uploaded application code, when `code_source` is configured.
- `NUM_NODES`: total number of nodes.
- `LOCAL_WORLD_SIZE`: GPUs per node.
- `WORLD_SIZE`: total number of processes.
- `POD_RANK`: current node rank (0-indexed). Also injected as `NODE_RANK`.
- `LOCAL_ADDR`: local node IP (multi-node only).
- `MASTER_ADDR`: rank-0 coordination address (multi-node only).
- `MASTER_PORT`: rank-0 coordination port (multi-node only).

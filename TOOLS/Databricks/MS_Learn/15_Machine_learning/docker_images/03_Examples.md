---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/docker_images/03_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use custom Docker images with AI Runtime - Examples

[← Use a Docker image in a workload](<02_Use_a_Docker_image_in_a_workload.md>) · [Build your own image →](<04_Build_your_own_image.md>) · section 3/5 of [Use custom Docker images with AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Push a custom Docker image to Artifact Registry and use its Unity Catalog name in an AI Runtime workload submitted with the Databricks CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following examples show how to run uploaded application code and distributed training with a custom image.

### Run uploaded application code

Use `code_source` to upload application code separately from the image. You can edit and resubmit your code without rebuilding the image. Install the code's Python and system dependencies in the image.

Place `train.py` in a local `src` directory next to `workload.yaml`. The following configuration uploads `src` and runs its `train.py` inside the custom image:

```yaml
experiment_name: my-dcs-uploaded-code
environment:
  unity_catalog_image: main.ml.training:v1
compute:
  num_accelerators: 1
  accelerator_type: GPU_1xA10
code_source:
  root_path: ./src
command: |-
  cd "$CODE_SOURCE_PATH"
  python3 train.py
```

`root_path` resolves relative to `workload.yaml`. AI Runtime sets `$CODE_SOURCE_PATH` to the uploaded directory's path in the container. See [code\_source](<../yaml_config/_index.md>) for code source options.

### Multi-node H100 with RDMA

For multi-node H100 jobs that need full network bandwidth on AWS p5 instances, base your image on one of the [Databricks base images](#databricks-base-images) with NCCL and EFA preconfigured:

```yaml
experiment_name: my-dcs-distributed
environment:
  unity_catalog_image: main.ml.training:v1
compute:
  num_accelerators: 16 # 2 nodes × 8 H100
  accelerator_type: GPU_8xH100
command: |-
  torchrun \
    --nnodes="${NUM_NODES}" \
    --nproc_per_node="${LOCAL_WORLD_SIZE}" \
    --node_rank="${POD_RANK}" \
    --rdzv_endpoint="${MASTER_ADDR}:${MASTER_PORT}" \
    /app/train.py
```

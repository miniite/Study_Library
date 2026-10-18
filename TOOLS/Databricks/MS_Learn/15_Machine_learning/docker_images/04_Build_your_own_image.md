---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/docker_images/04_Build_your_own_image"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use custom Docker images with AI Runtime - Build your own image

[← Examples](<03_Examples.md>) · [Troubleshooting →](<05_Troubleshooting.md>) · section 4/5 of [Use custom Docker images with AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Push a custom Docker image to Artifact Registry and use its Unity Catalog name in an AI Runtime workload submitted with the Databricks CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When building your own image, Databricks recommends using `databricks-ai-runtime` skill with a coding agent or starting from a Databricks base image.

### Use a coding agent

Install the **databricks-ai-runtime** Claude Code skill for step-by-step Dockerfile guidance, including building from scratch, CUDA/NCCL/EFA compatibility, common problems, and a pre-build checklist. This skill requires Databricks CLI version 1.0.0 or newer.

```shell
databricks aitools install --skills databricks-ai-runtime
```

### Databricks base images

Databricks publishes base images on Docker Hub at [`databricksruntime/air`](https://hub.docker.com/r/databricksruntime/air/tags) with CUDA, NCCL, and cloud-specific networking (AWS EFA or Azure InfiniBand) preconfigured.

| Tag | Variant | CUDA | Use when |
| --- | --- | --- | --- |
| `dcs-base-azure-runtime` | Runtime | 12 | Installing pre-built wheels only |
| `dcs-base-azure-devel` | Devel | 12 | Compiling CUDA extensions (requires `nvcc`) |

The following Dockerfile adds PyTorch to a Databricks base image. The base images provide Python at `/opt/venv`, managed by `uv`. `uv pip install` targets that environment by default. To use a different environment, create and activate a venv before running `uv pip install`.

To include your training script in the image, place `train.py` next to the Dockerfile. The Dockerfile copies it to `/app/train.py`. If you [upload application code with `code_source`](#uploaded-code), omit the `COPY` instruction and keep `train.py` in your source directory instead.

```dockerfile
FROM databricksruntime/air:dcs-base-azure-runtime

RUN uv pip install --no-cache \
    torch==2.6.0 torchvision==0.21.0 torchaudio==2.6.0

RUN uv pip install --no-cache \
    transformers==4.45.0 \
    accelerate==0.34.0 \
    'mlflow>=3.6'

COPY ./train.py /app/train.py
```

Build the image locally:

```shell
docker build --platform linux/amd64 -t my-training-image:v1 .
```

Then follow [Get started with Artifact Registry](<../../18_Compute/get_started/_index.md>) to tag and push the image to Artifact Registry. Use the resulting `<catalog>.<schema>.<image>:<tag>` name as `environment.unity_catalog_image` in the workload YAML.

Tip

Alternatively, use the [`databricks air images push` helper command](<../image_push.md>) in Databricks CLI and follow the interactive prompts.

## Limitations

- Images must be stored in Artifact Registry in the workspace where you submit the workload.
- Image size must be under 20 GB.
- `WORKDIR` is not honored at runtime. Use absolute paths for files baked into the image. For example, use `python /app/train.py`, not `python train.py`.
- You cannot use `environment.dependencies` or `environment.version` with `environment.unity_catalog_image`. If you need extra packages beyond what is in the image, you must add them to the Dockerfile.

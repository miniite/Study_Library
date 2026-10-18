---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers_standard/02_Step_2_Build_your_custom_image"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for standard compute - Step 2: Build your custom image

[← Requirements](<01_Requirements.md>) · [Step 3: Push your image to a registry →](<03_Step_3_Push_your_image_to_a_regist.md>) · section 2/6 of [Databricks Container Services for standard compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to customize Azure Databricks standard compute with Docker images using Databricks Container Services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These instructions show you how to build a custom image by extending a Databricks-provided base image (recommended). The base image contains the dependencies required to launch your workloads, such as Ubuntu, Python, and JDK. Select a base image whose [minimum Databricks Runtime requirement](#requirements) is met by your compute, and layer your customizations on top. Rebuild your image periodically to pick up the latest patches from the base image. The examples in this article use `v6-standard` with Databricks Runtime 19.

If you would like to build a minimal base image from scratch, see [Reference: build a minimal base image from scratch](#image-from-scratch).

### Step 2a: Pull the base image

To pull the base image, run:

```bash
docker pull databricksruntime/environment:v6-standard
```

### Step 2b: Write a Dockerfile that extends the base image

Install custom Python packages into the base image's `/databricks/python3` virtual environment. This is the system virtual environment that launches your workloads.

```dockerfile
FROM databricksruntime/environment:v6-standard

RUN /databricks/python3/bin/python -m pip install <your python package>
```

The following example shows how to install a package from a custom package index without retaining the index URL in the runtime environment. Override `PIP_INDEX_URL` at build time when you use a private index.

```dockerfile
FROM databricksruntime/environment:v6-standard

ARG PIP_INDEX_URL=https://pypi.org/simple

RUN PIP_INDEX_URL="${PIP_INDEX_URL}" \
    /databricks/python3/bin/python -m pip install --no-cache-dir simplejson
```

You can use any standard Dockerfile instruction (for example, `RUN`, `ENV`, `WORKDIR`, `COPY`). The following instructions are ignored because of how Azure Databricks launches your workload:

- `USER`
- `CMD`
- `ENTRYPOINT`
- `EXPOSE`
- `HEALTHCHECK`
- `SHELL`
- `STOPSIGNAL`

Note

For Scala workloads, copy your JAR files into the `/scala-jars/user` directory in the image and `chmod 0644` them so the sandbox user can read them. Azure Databricks loads JARs from this path onto the Scala REPL classpath and Scala UDF classpaths.

### Step 2c: Build the image

To build the image, run:

```bash
docker build -f <your-dockerfile> -t <registry-url>/<project>[/<repo>]:<tag> .
```

Warning

Test your custom image thoroughly on an Azure Databricks compute. An image that works on a local or build machine might fail to start, silently disable features, or stop working when launched on Azure Databricks.

### Reference: build a minimal base image from scratch

If you need full control over the contents of your base image (for example, to meet strict image-size, supply-chain, or compliance requirements), you can build a minimal, Python-focused image from scratch instead of extending `databricksruntime/environment:v6-standard`.

The from-scratch reference recreates the essential Python environment only. It does not include the JDK or other non-Python runtime components from `v6-standard` and does not support Scala workloads. Extend the Databricks-provided base image when your workloads require those components.

Warning

Building from scratch is an advanced option. You take on responsibility for tracking upstream changes to the `v6-standard` image, including Python pins, security patches, platform tooling, and the platform-required files under `/databricks/` and `/etc/environment`. Databricks recommends extending `databricksruntime/environment:v6-standard` as shown earlier in [Step 2](#step-2).

Databricks provides reference files that recreate the essential Python environment of each base image. Download the Dockerfile and dependency file for your base image into the same directory before building. Save `Dockerfile.txt` as `Dockerfile`.

| Base image | Dockerfile | Dependency file |
| --- | --- | --- |
| `v6-standard` | [Dockerfile.txt](https://learn.microsoft.com/en-us/azure/databricks/_static/examples/dcs-standard-compute-minimal-base-v6/dockerfile.txt) | [pyproject.toml](https://learn.microsoft.com/en-us/azure/databricks/_static/examples/dcs-standard-compute-minimal-base-v6/pyproject.toml) |
| `v5-standard` | [Dockerfile.txt](https://learn.microsoft.com/en-us/azure/databricks/_static/examples/dcs-standard-compute-minimal-base/dockerfile.txt) | [requirements.txt](https://learn.microsoft.com/en-us/azure/databricks/_static/examples/dcs-standard-compute-minimal-base/requirements.txt) |

To build the image, run:

```bash
docker build -t <your-registry>/<repo>:<tag> .
```

If your build host cannot reach `https://pypi.org`, override the pip index at build time by running:

```bash
docker build --build-arg PIP_INDEX_URL=https://your-mirror/simple -t <your-registry>/<repo>:<tag> .
```

Before continuing to the next step, verify that the curated Python packages import cleanly by running:

```bash
docker run --rm --cpus 2 <your-registry>/<repo>:<tag> \
  /databricks/python3/bin/python -c \
  "import pandas, numpy, pyarrow, mlflow, databricks.connect; print('OK')"
```

---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers/02_Step_1_Build_your_base"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for dedicated compute - Step 1: Build your base

[← Requirements](<01_Requirements.md>) · [Step 2: Push your base image →](<03_Step_2_Push_your_base_image.md>) · section 2/5 of [Databricks Container Services for dedicated compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Databricks Container Services runs compute from a custom Docker image for full control over system libraries, a locked-down environment, and Docker CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends that you build your Docker base from a base that Databricks has built and tested. It is also possible to build your Docker base from scratch. This section describes the two options.

### Option 1. Use a base built by Databricks

This example uses the `16.4-LTS` tag for an image that will target a compute with Databricks Runtime 16.4 LTS:

```bash
FROM databricksruntime/standard:16.4-LTS
...
```

To specify additional Python libraries, such as the latest version of pandas and urllib, use the container-specific version of `pip`. For the `databricksruntime/standard:16.4-LTS` container, include the following:

```bash
RUN /databricks/python3/bin/pip install pandas
RUN /databricks/python3/bin/pip install urllib3
```

Base images are hosted on Docker Hub at <https://hub.docker.com/u/databricksruntime>. The Dockerfiles used to generate these bases are at <https://github.com/databricks/containers>.

Note

Docker Hub hosted images with Tags with “-LTS” suffix will be patched. All other images are examples and are not patched regularly.

Note

The base images `databricksruntime/standard` and `databricksruntime/minimal` are not to be confused with the unrelated `databricks-standard` and `databricks-minimal` environments included in the no longer available Databricks Runtime with Conda (Beta).

### Option 2. Build your own Docker base

You can also build your Docker base from scratch. The Docker image must meet these requirements:

- A JDK as Java on the system `PATH`. The required version depends on your target Databricks Runtime version.
- bash
- iproute2 ([ubuntu iproute](https://packages.ubuntu.com/search?keywords=iproute2))
- coreutils ([ubuntu coreutils](https://packages.ubuntu.com/search?keywords=coreutils))
- procps ([ubuntu procps](https://packages.ubuntu.com/search?keywords=procps))
- sudo ([ubuntu sudo](https://packages.ubuntu.com/search?keywords=sudo))
- acl ([ubuntu acl](https://packages.ubuntu.com/search?keywords=acl)), required by recent Databricks Runtime versions that install libraries under a dedicated `libraries` user
- Ubuntu Linux

Note

Match the JDK to the default Java version of your target Databricks Runtime version. For the exact JDK version that is included with a specific runtime, see the [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for that runtime version.

To build your own image from scratch, you must create the virtual environment. You must also include packages that are built into Databricks compute, such as Python and R. To get started, you can use the appropriate base image:

- For R: `databricksruntime/rbase`
- For Python: `databricksruntime/python`
- For the minimal image built by Databricks: `databricksruntime/minimal`

You can also refer to the example [Dockerfiles in GitHub](https://github.com/databricks/containers).

Note

Databricks recommends using Ubuntu Linux; however, it is possible to use Alpine Linux. To use Alpine Linux, you must include these files:

- [alpine coreutils](https://www.gnu.org/software/coreutils/)
- [alpine procps](https://pkgs.alpinelinux.org/packages?name=procps-ng)
- [alpine sudo](https://pkgs.alpinelinux.org/packages?name=sudo)

In addition, you must set up Python, as shown in this [example Dockerfile](https://github.com/databricks/containers/blob/master/experimental/alpine/minimal/Dockerfile).

Warning

Test your custom container image thoroughly on an Azure Databricks compute. Your container may work on a local or build machine, but when your container is launched on Azure Databricks the compute launch may fail, certain features may become disabled, or your container may stop working, even silently. In worst-case scenarios, it could corrupt your data or accidentally expose your data to external parties.

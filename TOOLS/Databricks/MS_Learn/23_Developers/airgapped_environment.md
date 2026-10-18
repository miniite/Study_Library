---
id: "TOOLS/Databricks/MS_Learn/23_Developers/airgapped_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/airgapped-environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up Declarative Automation Bundles to work in an air-gapped environment

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/airgapped-environment)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up Declarative Automation Bundles to work in an air-gapped environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/airgapped-environment](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/airgapped-environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Declarative Automation Bundles depend on external libraries and tools to function properly. The locations (URLs) of these dependencies need to be accessible or bundle initialization fails. Because of this, before using Declarative Automation Bundles in an air-gapped network environment that doesn't have access to the internet, you must download the Docker container image provided by the Databricks CLI and manage your Declarative Automation Bundles through Docker.

## Download the Docker container image

The Databricks CLI Docker container image supports ARM64 and AMD64 CPU architectures, and is available in the [Databricks CLI GitHub repository](https://github.com/databricks/cli/pkgs/container/cli). You can download the latest available image by running the following command:

```bash
docker pull ghcr.io/databricks/cli:latest
```

If you want to download an image associated with a certain Databricks CLI version, specify the version as shown below:

```bash
docker pull ghcr.io/databricks/cli:v0.218.0
```

## Manage your Declarative Automation Bundles through Docker

Once you have downloaded the appropriate Docker container, you can use the Docker CLI to execute `databricks bundle` commands, either directly or interactively.

### Direct execution

To directly execute `bundle` commands, use `docker run`. For example, the following command deploys the bundle located at `/my-bundle`:

```bash
docker run -v /my-bundle:/my-bundle -e DATABRICKS_HOST=... -e DATABRICKS_TOKEN=... --workdir /my-bundle ghcr.io/databricks/cli:latest bundle deploy
```

In the example above, `-v /my-bundle:/my-bundle` mounts `my-bundle` into the Docker container's file system using the same bundle name, `-e DATABRICKS_HOST=... -e DATABRICKS_TOKEN=...` authenticates the Databricks CLI by passing host and credentials as environment variables, and `--workdir /my-bundle ghcr.io/databricks/cli:latest` sets the current working directory to `/my-bundle`. Additional `docker run` command options can be found in the [Docker Documentation](https://docs.docker.com/reference/cli/docker/container/run).

### Interactive execution

To interactively execute `bundle` commands, start by using `docker run` with the `-it` and `--entrypoint` options to launch an integrated `sh` terminal session that is attached to the container, as shown below:

```bash
docker run -v /my-bundle:/my-bundle -e DATABRICKS_HOST=... -e DATABRICKS_TOKEN=... -it --entrypoint /bin/sh --workdir /my-bundle ghcr.io/databricks/cli:latest
```

When the Docker terminal session starts, you can execute `bundle` commands directly in the terminal. The following example deploys the bundle named `my-bundle`:

```
/my-bundle # databricks bundle deploy
```

The volume mounts sync bidirectionally so you can make changes to your bundle locally and then use this Docker terminal session to execute `bundle` commands. In this case you do not need to execute `docker run` again.

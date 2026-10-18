---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cdktf/02_Step_1_Create_a_CDKTF_project"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Terraform CDK Databricks Provider - Step 1: Create a CDKTF project

[← Requirements](<01_Requirements.md>) · [Step 2: Define resources →](<03_Step_2_Define_resources.md>) · section 2/5 of [Terraform CDK Databricks Provider](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to use the Cloud Development Kit for Terraform (CDKTF) to build, deploy, and manage Databricks resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, on your local development machine you set up the necessary directory structure for a CDKTF project. You then create your CDKTF project within this directory structure.

1. Create an empty directory for your CDKTF project, and then switch to it. Run the following commands in your terminal or with PowerShell:

   ### Unix, Linux, and macOS

   ```bash
   mkdir cdktf-demo
   cd cdktf-demo
   ```

   ### Windows

   ```powershell
   md cdktf-demo
   cd cdktf-demo
   ```
2. Create a CDKTF project by running the following command:

   ```bash
   cdktf init --template=python --local
   ```
3. When prompted for a **Project Name**, accept the default project name of `cdktf-demo` by pressing **Enter**.
4. When prompted for a **Project Description**, accept the default project description by pressing **Enter**.
5. If prompted **Do you want to start from an existing Terraform project**, enter `N` and press **Enter**.
6. If prompted **Do you want to send crash reports to the CDKTF team**, enter `n` and press **Enter**.

The CDKTF creates the following files and subdirectories in your `cdktf-demo` directory:

- `.gitignore`, which is a list of files and directories that Git ignores if you want to push this project into a remote Git repository.
- `cdktf.json`, which contains configuration settings for your CDKTF project. See [Configuration File](https://www.terraform.io/cdktf/create-and-deploy/configuration-file) for more information on configuration settings.
- `help`, which contains information about some next steps you can take to work with your CDKTF project.
- `main-test.py`, which contains supporting unit tests that you can write for your CDKTF project. See [Unit Tests](https://cdk.tf/testing) for more information on unit testing.
- `main.py`, which contains the Python code that you write for your CDKTF project.
- `Pipfile` and `Pipfile.lock`, which manage code dependencies for your CDKTF project.

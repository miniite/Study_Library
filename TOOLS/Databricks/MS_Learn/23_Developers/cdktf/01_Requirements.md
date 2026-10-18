---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cdktf/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Terraform CDK Databricks Provider - Requirements

[← overview](<_index.md>) · [Step 1: Create a CDKTF project →](<02_Step_1_Create_a_CDKTF_project.md>) · section 1/5 of [Terraform CDK Databricks Provider](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use the Cloud Development Kit for Terraform (CDKTF) to build, deploy, and manage Databricks resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must have an Azure Databricks workspace, as this article deploys resources into an existing workspace.

On your local development machine, you must have the following installed:

- [Terraform](https://www.terraform.io/), version 1.1 or higher. To check whether you have Terraform installed, and to check the installed version, run the command `terraform -v` from your terminal or with PowerShell. [Install Terraform](https://www.terraform.io/downloads), if you do not have it already installed.

  ```bash
  terraform -v
  ```
- [Node.js](https://nodejs.org/), version 16.13 or higher, and [npm](https://github.com/npm/cli). To check whether you have Node.js and `npm` installed, and to check the installed versions, run the commands `node -v` and `npm -v`. The latest versions of Node.js already include `npm`. [Install Node.js and npm by using Node Version Manager (nvm)](https://github.com/nvm-sh/nvm), if you do not have Node.js and `npm` already installed.

  ```bash
  node -v
  npm -v
  ```
- The [CDKTF CLI](https://www.terraform.io/cdktf/cli-reference/cli-configuration). To check whether you have the CDKTF CLI installed, and to check the installed version, run the command `cdktf --version`. [Install the CDKTF CLI by using npm](https://www.terraform.io/cdktf/cli-reference/cli-configuration), if you do not have it already installed.

  ```bash
  cdktf --version
  ```

  Tip

  You can also install the CDKTF CLI on macOS with Homebrew. See [Install CDKTF](https://learn.hashicorp.com/tutorials/terraform/cdktf-install#install-cdktf).
- [Python](https://www.python.org/) version 3.7 or higher and [pipenv](https://pipenv.pypa.io/en/latest/) version 2021.5.29 or higher. To check whether you have Python and `pipenv` installed, and to check the installed versions, run the commands `python --version` and `pipenv --version`. [Install Python](https://www.python.org/downloads/) and [install pipenv](https://pipenv.pypa.io/en/latest/installation.html), if they are not already installed.

  ```bash
  python --version
  pipenv --version
  ```
- Azure Databricks authentication configured for the supported authentication type that you want to use. See [Authentication](https://registry.terraform.io/providers/databricks/databricks/latest/docs#authentication) in the Databricks Terraform provider documentation.

---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jenkins/01_Local_development_machine_setup"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD with Jenkins on Azure Databricks - Local development machine setup

[← overview](<_index.md>) · [Design the Jenkins Pipeline →](<02_Design_the_Jenkins_Pipeline.md>) · section 1/8 of [CI/CD with Jenkins on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to set up a CI/CD pipeline on Azure Databricks using Jenkins, an open source automation server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article's example uses Jenkins to instruct the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) and [Declarative Automation Bundles](<../bundles_ac2b9f.md>) to do the following:

1. Build a Python wheel file on your local development machine.
2. Deploy the built Python wheel file along with additional Python files and Python notebooks from your local development machine to an Azure Databricks workspace.
3. Test and run the uploaded Python wheel file and notebooks in that workspace.

To set up your local development machine to instruct your Azure Databricks workspace to perform the build and upload stages for this example, do the following on your local development machine:

### Step 1: Install required tools

In this step, you install the Databricks CLI, Jenkins, `jq`, and Python wheel build tools on your local development machine. These tools are required to run this example.

1. Install Databricks CLI version 0.205 or above, if you have not done so already. Jenkins uses the Databricks CLI to pass this example's test and run instructions on to your workspace. See [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
2. Install and start Jenkins, if you have not done so already. See [Installing Jenkins](https://www.jenkins.io/doc/book/installing/) for [Linux](https://www.jenkins.io/doc/book/installing/linux/), [macOS](https://www.jenkins.io/doc/book/installing/macos/), or [Windows](https://www.jenkins.io/doc/book/installing/windows/).
3. [Install jq](https://jqlang.github.io/jq/download/). This example uses `jq` to parse some JSON-formatted command output.
4. Use `pip` to install the [Python wheel build tools](https://wheel.readthedocs.io/en/stable/) with the following command (some systems might require you to use `pip3` instead of `pip`):

   ```bash
   pip install --upgrade wheel
   ```

### Step 2: Create a Jenkins Pipeline

In this step, you use Jenkins to create a Jenkins Pipeline for this article's example. Jenkins provides a few different project types to create CI/CD pipelines. Jenkins Pipelines provide an interface to define stages in a Jenkins Pipeline by using [Groovy](http://groovy-lang.org/) code to call and configure Jenkins plugins.

![Jenkins project types](<../../_media/jenkins_project_types_d5cb02_a9ec16.png>)

To create the Jenkins Pipeline in Jenkins:

1. After you start Jenkins, from your Jenkins **Dashboard**, click **New Item**.
2. For **Enter an item name**, type a name for the Jenkins Pipeline, for example `jenkins-demo`.
3. Click the **Pipeline** project type icon.
4. Click **OK**. The Jenkins Pipeline's **Configure** page appears.
5. In the **Pipeline** area, in the **Defintion** drop-down list, select **Pipeline script from SCM**.
6. In the **SCM** drop-down list, select **Git**.
7. For **Repository URL**, type the URL to the repository that is hosted by your third-part Git provider.
8. For **Branch Specifier**, type `*/<branch-name>`, where `<branch-name>` is the name of the branch in your repository that you want to use, for example `*/main`.
9. For **Script path**, type `Jenkinsfile`, if it is not already set. You create the `Jenkinsfile` later in this article.
10. Uncheck the box titled **Lightweight checkout**, if it is already checked.
11. Click **Save**.

### Step 3: Add global environment variables to Jenkins

In this step, you add three global environment variables to Jenkins. Jenkins passes these environment variables on to the Databricks CLI. The Databricks CLI needs the values for these environment variables to authenticate to your Azure Databricks workspace. This example uses OAuth machine-to-machine (M2M) authentication for a service principal (although other authentication types are also available). To set up OAuth M2M authentication for your Azure Databricks workspace, see [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>).

The three global environment variables for this example are:

- `DATABRICKS_HOST`, set to your Azure Databricks workspace URL, starting with `https://`. See [Workspace instance names, URLs, and IDs](<../../05_Workspace_UI/workspace_details.md#workspace-url>).
- `DATABRICKS_CLIENT_ID`, set to the service principal's client ID, which is also known as its application ID.
- `DATABRICKS_CLIENT_SECRET`, set to the service principal's Azure Databricks OAuth secret.

To set global environment variables in Jenkins, from your Jenkins **Dashboard**:

1. In the sidebar, click **Manage Jenkins**.
2. In the **System Configuration** section, click **System**.
3. In the **Global properties** section, check the box titled **Environment variables**.
4. Click **Add** and then enter the environment variable's **Name** and **Value**. Repeat this for each additional environment variable.
5. When you're finished adding environment variables, click **Save** to return to your Jenkins **Dashboard**.

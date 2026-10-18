---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_proxy/03_Set_up_Git_Server_Proxy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up private Git connectivity for Azure Databricks Git folders - Set up Git Server Proxy

[← How Git server proxy works](<02_How_Git_server_proxy_works.md>) · [Troubleshooting →](<04_Troubleshooting.md>) · section 3/5 of [Set up private Git connectivity for Azure Databricks Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about the Databricks Git server proxy for Git folders and how to configure your private Git repository to work with it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy](https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To enable private Git connectivity for Databricks Git folders, prepare your Git server instance, run the enablement notebook to create the proxy, and validate your configuration.

To set up the Git server proxy:

1. Prepare your Git server instance with static IP addresses and HTTPS transport.
2. Run the enablement notebook to create the proxy cluster.
3. Validate your configuration by cloning a repository.
4. Configure Git credentials for users.

### Prerequisites

Before you enable the proxy, verify the following:

- Your workspace has the Databricks Git folders feature enabled. See [Enable or disable Databricks Git folders](<../enable_disable_repos_with_api.md>).

- Your Git server instance is accessible from your Azure Databricks workspace's compute plane Azure virtual network (VNet), and has both HTTPS and personal access tokens (PATs) enabled.

Note

Git server proxy for Databricks works in all regions supported by your VNet.

### Step 1: Prepare your Git server instance

Important

To create a compute resource and complete this task, you must be a workspace admin with access rights.

Configure your Git server to accept connections from the proxy cluster and enable HTTPS transport.

Your enterprise Git server typically has an allowlist of IP addresses from which access is permitted. To allow the proxy cluster driver node to access your Git server, associate a static outbound IP address for traffic originating from your proxy cluster and add it to your Git server's allowlist.

1. Associate a static outbound IP address for traffic originating from your proxy cluster by [using Azure Firewall or an egress appliance](https://learn.microsoft.com/en-us/azure/databricks/kb/cloud/azure-vnet-single-ip).
2. Add the IP address from the previous step to your Git server's allowlist.

Then, configure your Git server instance to allow HTTPS transport:

- **GitHub Enterprise**: See [Which remote URL should I use](https://help.github.com/en/enterprise/2.20/user/github/using-git/which-remote-url-should-i-use) in the GitHub Enterprise help.
- **Bitbucket Server**: On the Bitbucket server administration page, click **Server settings** and select **HTTP(S) enabled**.

### Step 2: Run the enablement notebook

To enable the proxy:

1. Log into your Azure Databricks workspace as a workspace admin with access rights to create a cluster.
2. Import this notebook, which chooses the smallest instance type available from your cloud provider to run the Git proxy:

   Notebook: [Enable Git server proxy for Databricks Git folders for private Git server connectivity in Git folders](https://github.com/databricks/databricks-repos-proxy/blob/main/enable_git_proxy_jupyter.ipynb).
3. Click **Run all** to run the notebook, which performs the following tasks:

   - Creates [a single node compute resource](<../../18_Compute/configure/_index.md>) named "Databricks Git Proxy" that doesn't auto-terminate. This proxy service processes and forwards Git commands from your Azure Databricks workspace to your private Git server.
   - Enables a feature flag that controls whether Git requests in Databricks Git folders are proxied through the compute instance.

   As a best practice, create a job to run the Git proxy compute resource on a regular schedule. This keeps the Git proxy service available for your users.

Note

Running an additional long-running compute resource incurs extra Databricks Units (DBUs). To minimize costs, the notebook configures the proxy to use a single-node compute resource with an inexpensive node type. Modify the compute options to suit your needs. For pricing information, see the [Databricks pricing calculator](https://www.databricks.com/product/pricing/product-pricing/instance-types).

### Step 3: Validate your Git server configuration

To validate your Git server configuration, clone a repository hosted on your private Git server through the proxy cluster. A successful clone confirms that the Git server proxy is working for your workspace.

### Step 4: Create proxy-enabled Git repositories

After users configure their Git credentials, no further steps are required to create or synchronize repositories. To configure credentials and access repositories programmatically, see [Connect your Git provider to Databricks](<../get_access_tokens_from_git_provider/_index.md>).

## Remove global CAN ATTACH TO permissions

The Git server proxy doesn't require `CAN ATTACH TO` permission for any user. To prevent users from running arbitrary workloads on the proxy cluster, restrict cluster access control list (ACL) permissions on the proxy server:

1. Click **Compute** from the sidebar, and then choose the compute entry for the Git Server Proxy you're running.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and click **Permissions**.
3. From the dialog, remove the **Can Attach To** entry for **All workspace users**.

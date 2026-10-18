---
id: "TOOLS/Databricks/MS_Learn/23_Developers/troubleshoot"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/troubleshoot"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot the Databricks Terraform provider

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/troubleshoot)

<!-- explainer:start -->
> **From Microsoft Learn** - Troubleshoot common issues with the Databricks Terraform provider
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/troubleshoot](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/troubleshoot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides troubleshooting information for common errors when using the Databricks Terraform provider. For information about the Databricks Terraform provider, see [Databricks Terraform provider](<terraform/_index.md>).

Note

For Terraform-specific support, see the [Latest Terraform topics](https://discuss.hashicorp.com/c/terraform-core) on the HashiCorp Discuss website. For issues specific to the Databricks Terraform Provider, see [Issues](https://github.com/databrickslabs/terraform-provider-databricks/issues) in the **databrickslabs/terraform-provider-databricks** GitHub repository.

## Error: Failed to install provider

**Issue**: If you did not check in a `terraform.lock.hcl` file to your version control system, and you run the `terraform init` command, the following message appears: `Failed to install provider`. Additional output may include a message similar to the following:

```
Error while installing databrickslabs/databricks: v1.0.0: checksum list has no SHA-256 hash for "https://github.com/databricks/terraform-provider-databricks/releases/download/v1.0.0/terraform-provider-databricks_1.0.0_darwin_amd64.zip"
```

**Cause**: Your Terraform configurations reference outdated Databricks Terraform providers.

**Solution**:

1. Replace `databrickslabs/databricks` with `databricks/databricks` in all of your `.tf` files.

   To automate these replacements, run the following Python command from the parent folder that contains the `.tf` files to update:

   ```python
   python3 -c "$(curl -Ls https://dbricks.co/updtfns)"
   ```
2. Run the following Terraform command and then approve the changes when prompted:

   ```bash
   terraform state replace-provider databrickslabs/databricks databricks/databricks
   ```

   For information about this command, see [Command: state replace-provider](https://www.terraform.io/cli/commands/state/replace-provider) in the Terraform documentation.
3. Verify the changes by running the following Terraform command:

   ```bash
   terraform init
   ```

## Error: Failed to query available provider packages

**Issue**: If you did not check in a `terraform.lock.hcl` file to your version control system, and you run the `terraform init` command, the following message appears: `Failed to query available provider packages`.

**Cause**: Your Terraform configurations reference outdated Databricks Terraform providers.

**Solution**: Follow the solution instructions in [Error: Failed to install provider](#troubleshooting-failed-to-install-provider).

## Enable logging

To help you troubleshoot issue, the Databricks Terraform provider outputs logs that you can enable by setting the `TF_LOG` environment variable to `DEBUG` or any other log level that Terraform supports.

By default, logs are sent to `stderr`. To send logs to a file, set the `TF_LOG_PATH` environment variable to the target file path.

For example, you can run the following command to enable logging at the debug level, and to output logs in monochrome format to a file named `tf.log` relative to the current working directory, while the `terraform apply` command runs:

```bash
TF_LOG=DEBUG TF_LOG_PATH=tf.log terraform apply -no-color
```

For more information about Terraform logging, see [Debugging Terraform](https://developer.hashicorp.com/terraform/internals/debugging).

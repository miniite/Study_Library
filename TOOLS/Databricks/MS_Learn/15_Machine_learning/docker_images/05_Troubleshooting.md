---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/docker_images/05_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use custom Docker images with AI Runtime - Troubleshooting

[← Build your own image](<04_Build_your_own_image.md>) · [overview ↑](<_index.md>) · section 5/5 of [Use custom Docker images with AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Push a custom Docker image to Artifact Registry and use its Unity Catalog name in an AI Runtime workload submitted with the Databricks CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For registry-related authentication, permission, image push, or image discovery errors, see [Troubleshoot Artifact Registry](<../../18_Compute/troubleshooting_1edbb3.md>).

### ssl.SSLError when loading dependencies

A custom image can fail at runtime with an OpenSSL error when a library tries to create an SSL context, for example:

```text
ssl.SSLError: [CRYPTO] unknown error (_ssl.c:3076)
```

The error appears while importing libraries that open network connections, such as `huggingface_hub`, and prevents them from loading.

This occurs because AI Runtime workloads run on hosts with Federal Information Processing Standards (FIPS) enabled. When the image's cryptographic libraries are not FIPS-compliant, OpenSSL fails to initialize in FIPS mode, so creating an SSL context fails.

**Recommended solution:**

Enterprise, government, healthcare, and finance workloads often depend on FIPS 140-2 or 140-3 compliance for FedRAMP, CMMC, or HIPAA audits. If your workload must remain FIPS-compliant, build your image with FIPS-compliant cryptographic libraries.

If your workload does not require FIPS compliance, you can disable FIPS mode by setting the `OPENSSL_FORCE_FIPS_MODE` environment variable to `0`. Doing so can silently break compliance requirements.

To disable FIPS mode, set it in your workload YAML under `env_variables`:

```yaml
env_variables:
  OPENSSL_FORCE_FIPS_MODE: '0'
```

Alternatively, set the variable in your Dockerfile so it applies to every workload that uses the image:

```dockerfile
ENV OPENSSL_FORCE_FIPS_MODE=0
```

Resubmit the workload and confirm the SSL error no longer appears when dependencies load.

## Additional resources

- [Databricks CLI quickstart for AI Runtime](<../quickstart.md>)
- [Workload YAML reference](<../yaml_config/_index.md>)
- [`air` command group](<../air_commands.md>)

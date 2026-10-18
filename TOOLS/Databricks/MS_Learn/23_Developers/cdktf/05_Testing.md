---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cdktf/05_Testing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Terraform CDK Databricks Provider - Testing

[← (Optional) Step 5: Make changes to a resource](<04_Optional_Step_5_Make_changes_to_a.md>) · [overview ↑](<_index.md>) · section 5/5 of [Terraform CDK Databricks Provider](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to use the Cloud Development Kit for Terraform (CDKTF) to build, deploy, and manage Databricks resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can test your CDKTF project before you deploy it. See [Unit Tests](https://developer.hashicorp.com/terraform/cdktf/test/unit-tests) in the CDKTF documentation.

For Python-based CDKTF projects, you can write and run tests by using the Python test framework [pytest](https://docs.pytest.org/) along with the `cdktf` package's `Testing` class. The following example file named `test_main.py` tests the CDKTF code in this article's preceding `main.py` file. The first test checks whether the project's notebook will contain the expected Base64-encoded representation of the notebook's content. The second test checks whether the project's job will contain the expected job name. To run these tests, run the `pytest` command from the project's root directory.

```python
from cdktf import App, Testing
from cdktf_cdktf_provider_databricks import job, notebook
from main import MyStack

class TestMain:
  app = App()
  stack = MyStack(app, "cdktf-demo")
  synthesized = Testing.synth(stack)

  def test_notebook_should_have_expected_base64_content(self):
    assert Testing.to_have_resource_with_properties(
      received = self.synthesized,
      resource_type = notebook.Notebook.TF_RESOURCE_TYPE,
      properties = {
        "content_base64": "ZGlzcGxheShzcGFyay5yYW5nZSgxMCkp"
      }
    )

  def test_job_should_have_expected_job_name(self):
    assert Testing.to_have_resource_with_properties(
      received = self.synthesized,
      resource_type = job.Job.TF_RESOURCE_TYPE,
      properties = {
        "name": "cdktf-demo-job"
      }
    )
```

## Additional resources

- [Terraform CDK Databricks provider construct reference](https://constructs.dev/packages/@cdktf/provider-databricks) for [TypeScript](https://constructs.dev/packages/@cdktf/provider-databricks?lang=typescript), [Python](https://constructs.dev/packages/@cdktf/provider-databricks?lang=python), [Java](https://constructs.dev/packages/@cdktf/provider-databricks?lang=java), [C#](https://constructs.dev/packages/@cdktf/provider-databricks?lang=dotnet), and [Go](https://constructs.dev/packages/@cdktf/provider-databricks?lang=go)
- [Enable logging](https://developer.hashicorp.com/terraform/cdktf/test/debugging#logging) for CDKTF applications

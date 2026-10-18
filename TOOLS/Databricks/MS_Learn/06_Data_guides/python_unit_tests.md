---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/python_unit_tests"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/python-unit-tests"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python unit testing in the workspace

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/files/python-unit-tests)

<!-- explainer:start -->
> **From Microsoft Learn** - Discover, run, and track Python unit tests directly in the Databricks workspace using the testing sidebar, inline glyphs, and results panel.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/python-unit-tests](https://learn.microsoft.com/en-us/azure/databricks/files/python-unit-tests); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides a suite of tools to discover, run, and track Python unit tests directly in the workspace. Use the testing sidebar pane, inline execution glyphs, and a dedicated results pane to manage your tests without leaving the workspace.

When you open a valid Python test file, a ![Experiments icon.](<../_media/beakericon_ba7428_36fcca.svg>) **Tests** icon appears in the left sidebar. Click it to open the testing sidebar pane and access run controls, status indicators, and results.

## Valid Python test files

Azure Databricks follows pytest naming conventions to detect test files, classes and cases.

The following file naming patterns are recognized as valid test files:

- `test_*.py`
- `*_test.py`

The following naming conventions detect test classes and cases:

- `test`-prefixed functions or methods outside of a class
- `test`-prefixed functions or methods inside `Test`-prefixed classes (without an `__init__` method)
- Methods decorated with `@staticmethod` or `@classmethod` inside `Test`-prefixed classes

For example:

Note

If the ![Experiments icon.](<../_media/beakericon_ba7428_36fcca.svg>) **Tests** icon does not appear after opening a file that matches these patterns, confirm that the file is active in the editor tab and that you are not in read-only view.

```python
class TestClass():
    def test_1(self):
        assert True

    def test_3(self):
        assert 4 == 3

def test_foo():
    assert "foo" == "bar"
```

## Tests sidebar panel

To open the Tests pane, click the **![Experiments icon.](<../_media/beakericon_ba7428_36fcca.svg>) Tests** icon in the left sidebar. This icon only appears when you have a valid Python test file active in the editor.

The pane automatically discovers tests in the current file. In a pipeline, Declarative Automation Bundles, or Git folder space with an attached cluster, test discovery covers all files in the space's folder. In other spaces, discovery is limited to the current file.

From the tests sidebar pane, you can:

- **Trigger test actions**:
  - ![Play double icon.](<../_media/playdoubleicon_9c0c07_2da91d.svg>) **Run all tests**
  - ![Refresh x icon.](<../_media/refreshxicon_6750e2_0ff96d.svg>) **Run all failed tests**
  - ![Refresh icon.](<../_media/refreshicon_5cd452_286656.svg>) **Refresh tests**
- **Monitor test status**: View the ![Check circle icon.](<../_media/checkcircleicon_58ba2d_76deca.svg>) pass or ![X circle icon.](<../_media/xcircleicon_cc15a2_d86e3b.svg>) fail status of each discovered test.
- **Filter tests**: Filter the test list by name or status. Use the search bar to filter by text or click ![Filter icon.](<../_media/filtericon_1da994_2884a6.svg>) to filter by status.
- **Run individual tests**: Execute specific tests directly from the pane. Hover over a test and click ![Play icon.](<../_media/playicon_6b724f_217fde.svg>).

![Tests sidebar panel](<../_media/pytest_panel_e5dd4d_4abb3c.png>)

## Run tests with inline glyphs

When you view a Python test file, run buttons appear inline next to each discovered test case. Click ![Play icon.](<../_media/playicon_6b724f_217fde.svg>) to run that test. After each run, the icon updates to indicate whether the test passed or failed.

![Tests inline glyphs](<../_media/pytest_exec_glyphs_d18640_bb6335.png>)

## View inline failure indicators

If a unit test fails, an inline failure indicator appears on the line that caused the failure. Click the indicator to open a modal that displays the full error message.

![Tests failure indicators](<../_media/pytest_failure_indicator_77fb20_405a3a.png>)

## View test results

When you are on a valid Python test file, a **Testing** tab is available in the bottom pane. The tab displays the results of the most recent test run, including a full summary and individual test case results.

Hover over a test case to access two options:

- ![File code icon.](<../_media/filecodeicon_5dcb8c_3f25f3.svg>) **Navigate to test**
- ![Play icon.](<../_media/playicon_6b724f_217fde.svg>) **Run test**

![Testing bottom panel](<../_media/pytest_bottom_panel_4665d6_1d3cf5.png>)

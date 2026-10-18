---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/test_notebooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/test-notebooks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Test Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/test-notebooks)

<!-- explainer:start -->
> **From Microsoft Learn** - Test code directly in Azure Databricks notebooks using built-in libraries like unittest, widgets to switch modes, scheduled runs, and Git folders.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/test-notebooks](https://learn.microsoft.com/en-us/azure/databricks/notebooks/test-notebooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can test code directly in Databricks notebooks using built-in libraries like `unittest`, widgets to switch between test and normal runs, and scheduled jobs. Use these techniques separately or together.

For a detailed walkthrough of how to set up and organize functions and unit tests in Databricks notebooks, see [Unit testing for Databricks notebooks](<testing/_index.md>).

Many unit testing libraries work directly within the notebook. For example, you can use the built-in Python [`unittest`](https://docs.python.org/3/library/unittest.html) package to test notebook code.

```python
def reverse(s):
    return s[::-1]

import unittest

class TestHelpers(unittest.TestCase):
    def test_reverse(self):
        self.assertEqual(reverse('abc'), 'cba')

r = unittest.main(argv=[''], verbosity=2, exit=False)
assert r.result.wasSuccessful(), 'Test failed; see logs above'
```

Test failures appear in the output area of the cell.

![Unit test failure](<../_media/test_failure_output_307a78_858de7.png>)

## Use Databricks widgets to select notebook mode

You can use [widgets](<widgets/_index.md>) to distinguish test invocations from normal invocations in a single notebook. The following code produces the example shown in the screenshot:

```python
dbutils.widgets.dropdown("Mode", "Test", ["Test", "Normal"])

def reverse(s):
  return s[::-1]

if dbutils.widgets.get('Mode') == 'Test':
  assert reverse('abc') == 'cba'
  print('Tests passed')
else:
  print(reverse('desrever'))
```

The first line generates the **Mode** drop-down menu:

![Widget customize execution](<../_media/test_mode_widget_3a10cc_7cfc9e.png>)

## Hide test code and results

To hide test code and results, select **Hide Code** or **Hide Result** from the [cell actions menu](<basic_editing/05_Cell_actions.md#cell-actions>). Errors are displayed even if results are hidden.

## Schedule tests to run automatically

To run tests periodically and automatically, you can use [scheduled notebooks](<schedule_notebook_jobs.md>). You can configure the job to send [notification emails](<../07_Data_Engineering/notifications.md>) to an email address that you specify.

![Scheduled notebook test](<../_media/test_failure_notification_384cbc_24727f.png>)

## Separate test code from the notebook

You can keep your test code separate from your notebook using either `%run` or Databricks Git folders. When you use `%run`, test code is included in a separate notebook that you call from another notebook. When you use Databricks Git folders, you can [keep test code in non-notebook source code files](<share_code.md#reference-source-code-files-using-git>).

This section shows some examples of using `%run` and Databricks Git folders to separate your test code from the notebook.

## Use `%run`

The screenshot below shows how to use `%run` to run a notebook from another notebook. For more information about using `%run`, see [Use `%run` to import a notebook](<notebook_workflows/_index.md>). The code used to generate the examples is shown following the screenshot.

![Initial test code](<../_media/notebook_test_shared_0e63d4_325fdc.png>)

![Separating test code](<../_media/notebook_test_shared_run_189fe9_2f6de2.png>)

Here is the code used in the example. This code assumes that the notebooks **shared-code-notebook** and **shared-code-notebook-test** are in the same workspace folder.

**shared-code-notebook**:

```python
def reverse(s):
  return s[::-1]
```

**shared-code-notebook-test**:

In one cell:

```python
%run ./shared-code-notebook
```

In a subsequent cell:

```python
import unittest

class TestHelpers(unittest.TestCase):
    def test_reverse(self):
        self.assertEqual(reverse('abc'), 'cba')

r = unittest.main(argv=[''], verbosity=2, exit=False)
assert r.result.wasSuccessful(), 'Test failed; see logs above'
```

## Use Databricks Git folders

For code stored in a [Databricks Git folder](<../23_Developers/repos.md>), you can call the test and run it directly from a notebook.

![Notebook testing invocation](<../_media/sh_unittest_invocation_0416c2_50666c.png>)

You can also use [web terminal](<../18_Compute/web_terminal.md>) to run tests in source code files just as you would on your local machine.

![Git folders testing invocation](<../_media/test_code_repos_8b04a5_73e585.png>)

## Set up a CI/CD-style workflow

For notebooks in a [Databricks Git folder](<../23_Developers/repos.md>), you can set up a CI/CD-style workflow by configuring notebook tests to run for each commit. See [Databricks GitHub Actions](<../23_Developers/github/_index.md>).

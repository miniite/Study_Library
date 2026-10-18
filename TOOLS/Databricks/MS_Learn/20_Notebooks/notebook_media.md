---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_media"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-media"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add images, equations, and other media to Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-media)

<!-- explainer:start -->
> **From Microsoft Learn** - Display images, mathematical equations, HTML, and links to other notebooks from Markdown cells in your Databricks notebooks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-media](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-media); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks notebooks can display images, mathematical equations, HTML, and links to other notebooks, all from Markdown cells.

## Display images

Azure Databricks supports displaying images in Markdown cells. There are several ways to display images:

- **Paste**: Paste an image from your clipboard using `⌘`+`V` (mac) or `Ctrl`+`V` (Windows). The image is uploaded to the current workspace directory and displayed in the cell.
- **Drag and drop**: Drag and drop images from your local file system into markdown cells. The image is uploaded to the current workspace directory and displayed in the cell.

  
- **Display images from your workspace**: Use either absolute paths or relative paths to display images stored in your workspace with the following syntax:

  ```md
  %md
  

  
  ```

  
- **Display images stored in volumes**: Use absolute paths to display images stored in volumes with the following syntax:

  ```md
  %md
  
  ```
- **Display external images**: Use URLs to display external images with the following syntax:

  ```md
  %md
  
  ```

## Display mathematical equations

Notebooks support [KaTeX](https://github.com/Khan/KaTeX/wiki) for displaying mathematical formulas and equations. For example,

```md
%md
\\(c = \\pm\\sqrt{a^2 + b^2} \\)

\\(A{\_i}{\_j}=B{\_i}{\_j}\\)

$$c = \\pm\\sqrt{a^2 + b^2}$$

\\[A{_i}{_j}=B{_i}{_j}\\]
```

renders as:

![Rendered equation 1](<../_media/equations_8d7522_619533.png>)

and

```md
%md
\\( f(\beta)= -Y_t^T X_t \beta + \sum log( 1+{e}^{X_t\bullet\beta}) + \frac{1}{2}\delta^t S_t^{-1}\delta\\)

where \\(\delta=(\beta - \mu\_{t-1})\\)
```

renders as:

![Rendered equation 2](<../_media/equations2_fc20c7_6e8619.png>)

## Include HTML

You can include HTML in a notebook by using the function `displayHTML`. See [HTML, D3, and SVG in notebooks](https://learn.microsoft.com/en-us/azure/databricks/visualizations/html-d3-and-svg) for an example of how to do this.

When your workspace uses the dark theme, Azure Databricks adapts the colors of `displayHTML` outputs for dark mode. To learn how outputs render in dark mode and how to exclude specific elements with the `nodarkmode` class, see [HTML outputs in dark mode](<notebook_ui.md#html-outputs-dark-mode>).

Note

By default, the `displayHTML` iframe is served from the domain `databricksusercontent.com`, and the iframe sandbox includes the `allow-same-origin` attribute. Your browser must be able to access `databricksusercontent.com`. If your corporate network blocks the domain, ask your IT department to add it to an allowlist.

If `databricksusercontent.com` can't be reached, Databricks will automatically run `displayHTML` iframes in strict sandbox mode. This mode can render simple HTML results. To turn off strict sandbox mode, go to **Settings** > **Developer**, scroll to the bottom of the page, and click **Click to turn off strict sandbox**.

![Turn off strict sandbox mode from the Developer settings page.](<../_media/displayhtml_strict_sandbox_setting_a1218_71b2f7.png>)

## Link to other notebooks

You can link to other notebooks or folders in Markdown cells using relative paths. Specify the `href`
attribute of an anchor tag as the relative path, starting with a `$` and then follow the same
pattern as in Unix file systems:

```md
%md
<a href="$./myNotebook">Link to notebook in same folder as current notebook</a>
<a href="$../myFolder">Link to folder in parent folder of current notebook</a>
<a href="$./myFolder2/myNotebook2">Link to nested notebook</a>
```

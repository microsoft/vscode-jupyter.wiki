# Welcome to the New VS Code Notebook Experience! 

Whether you're new to the notebook experience in VS Code or a seasoned user, we'd like you to know that our experience has been revamped to provide:
The Jupyter Extension uses the [built-in notebook support](https://code.visualstudio.com/api/extension-guides/notebook#:~:text=The%20Notebook%20API%20allows%20Visual%20Studio%20Code%20extensions,allows%20for%20similar%20experiences%20inside%20Visual%20Studio%20Code.) from VS code. This UI gives a number of advantages to users of notebooks:

-   Out of the box support for VS Code's vast array of basic code editing features like [hot exit](https://code.visualstudio.com/docs/editor/codebasics#_hot-exit), [find & replace](https://code.visualstudio.com/docs/editor/codebasics#_find-and-replace), and [code folding](https://code.visualstudio.com/docs/editor/codebasics#_folding). 
-   Editor extensions, like [VIM](https://marketplace.visualstudio.com/items?itemName=vscodevim.vim), [bracket colorization](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer), linters and many more are available while editing a cell. 
-   Deep integration with general workbench and file-based features in VS Code like , [outline view](https://code.visualstudio.com/docs/getstarted/userinterface#_outline-view) (Table of Contents), [breadcrumbs](https://code.visualstudio.com/docs/getstarted/userinterface#_breadcrumbs) and [other operations](https://code.visualstudio.com/docs/getstarted/userinterface).
-   Fast load times for Jupyter notebook (.ipynb) files. Any notebook file is loaded and rendered as quickly as possible, while execution-related operations are initialized behind the scenes.
-   Includes a [notebook-friendly diff tool](https://code.visualstudio.com/docs/datascience/jupyter-notebooks#_custom-notebook-diffing), making it much easier to compare and see differences between code cells, output and metadata.
-   Extensibility beyond what the Jupyter extension provides. Extensions can now add their own language or runtime-specific take on notebooks, such as the [.NET Interacive Notebooks](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.dotnet-interactive-vscode) and [Gather](https://marketplace.visualstudio.com/items?itemName=ms-python.gather)
-   While the Jupyter extension comes packaged with a large set of the most commonly used renderers for output, the marketplace supports [custom installable renderers](https://marketplace.visualstudio.com/search?term=tag%3Arenderer&target=VSCode&category=All%20categories&sortBy=Relevance) to make working with your notebooks even more productive. To get started writing your own, see [VS Code's renderer api documentation](https://code.visualstudio.com/api/extension-guides/notebook#notebook-renderer).

Please be sure to let us know what you think of the new experience by filing an issue in our [repo](https://github.com/microsoft/vscode-jupyter/issues/new/choose). You may also be prompted to fill out an optional survey along the way. We would love it if you took some time to respond!

### Notebook Quick Start
* To create a new notebook open the command palette (Windows: Ctrl + Shift + P, iOS: Command + Shift + P) and select the command `"Jupyter: Create New Blank Jupyter Notebook"`
<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/CreateNewNotebook2.png" height = "177" width="629"/>

## History
In early 2020, the Jupyter extension team began a partnership with the VS Code core product team to help design implement a built-in, high-performance [notebook framework and api](https://code.visualstudio.com/api/extension-guides/notebook) on to which the Jupyter extension would transition its feature set. This effort has been commonly referred to as "Native Notebooks". For more detail see the original announcement about this effort [here](https://devblogs.microsoft.com/python/notebooks-are-getting-revamped/). Of course by the time you read this, the effort has been well underway and is close to being made the new default experience for everybody!

### Feedback, complaints, suggestions
* Please file bugs or enhancement requests at https://github.com/microsoft/vscode-jupyter/issues
* Dealing with some small annoyances that don't seem worth reporting or you're having a hard time describing? See if it already exists in this query: [Papercut Issues for Notebooks](https://github.com/microsoft/vscode-jupyter/issues?q=is%3Aissue+is%3Aopen+label%3Apapercut+). If it does, feel free to upvote or comment. If it doesn't please try to enter a new issue altogether as any and all feedback is welcome!

### Disabling the new experience
While we do plan on transitioning our notebook support completely over to the new notebook API and removing the old experience starting with VS Code 1.60, there are still some rough edges that may call for the need to temporarily fall back. To do that using VS Code 1.59, simply right click on the notebook file (.ipynb) your interested choose "Open With...", then select "Jupyter Notebook (custom)".

<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/OpenWith.gif" width="629"/>

Alternatively, you can change the default to open with the old editor while it still exists by choosing "Configure default editor for '*.ipynb'..." from the same dropdown.


## History
In early 2020, the Jupyter extension team began a partnership with the VS Code core product team to help design implement a built-in, high-performance [notebook framework and api](https://code.visualstudio.com/api/extension-guides/notebook) on to which the Jupyter extension would transition its feature set. This effort has been commonly referred to as "Native Notebooks". For more detail see the original announcement about this effort [here](https://devblogs.microsoft.com/python/notebooks-are-getting-revamped/). Of course by the time you read this, the effort has been well underway and is close to being made the new default experience for everybody!

### Feedback, complaints, suggestions
* Please file bugs or enhancement requests at https://github.com/microsoft/vscode-jupyter/issues
* Dealing with some small annoyances that don't seem worth reporting or you're having a hard time describing? See if it already exists in this query: [Papercut Issues for Notebooks](https://github.com/microsoft/vscode-jupyter/issues?q=is%3Aissue+is%3Aopen+label%3Apapercut+). If it does, feel free to upvote or comment. If it doesn't please try to enter a new issue altogether as any and all feedback is welcome!

### Enabling the new experience
There are two ways to enable the new experience:
1. Use VS code insiders (https://code.visualstudio.com/insiders/). It will pickup an 'insiders' version of the Jupyter Extension that automatically uses the new UI
2. Enable the '__NativeNotebookEditor__' experiment in your settings.json. This is done by adding these lines below:

```json
    "workbench.editorAssociations": {
        "*.ipynb": "jupyter-notebook"
    },
    "jupyter.experiments.optInto": [
         "__NativeNotebookEditor__"
    ],
```

### Disabling the new experience
2. Disable the '__NativeNotebookEditor__' experiment in your settings.json. This is done by removing these lines:

```json
    "workbench.editorAssociations": {
        "*.ipynb": "jupyter-notebook"
    },
    "jupyter.experiments.optInto": [
         "__NativeNotebookEditor__"
    ],
```
and adding these lines:
```json
    "jupyter.experiments.optOutFrom": [
         "NativeNotebookEditor"
    ],
```

### Notebook Quick Start
* To create a new notebook open the command palette (Windows: Ctrl + Shift + P, iOS: Command + Shift + P) and select the command `"Jupyter: Create New Blank Jupyter Notebook"`
<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/CreateNewNotebook2.png" height = "177" width="629"/>


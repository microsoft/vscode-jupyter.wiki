### Dealing with some small experience issues? See if your issue already exists under our "papercut" label, or create a new one here: [Papercut Issues for Notebooks](https://github.com/microsoft/vscode-jupyter/issues?q=is%3Aissue+is%3Aopen+label%3Apapercut+)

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


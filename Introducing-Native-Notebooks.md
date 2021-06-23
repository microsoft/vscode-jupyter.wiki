### Dealing with some small experience issues? See if your issue already exists under our "papercut" label, or create a new one here: [Papercut Issues for Notebooks](https://github.com/microsoft/vscode-jupyter/issues?q=is%3Aissue+is%3Aopen+label%3Apapercut+)

# Enabling the new experience
* There are two ways to enable the new experience:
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

# Notebook Quick Start
* To create a new notebook open the command palette (Windows: Ctrl + Shift + P, iOS: Command + Shift + P) and select the command `"Jupyter: Create New Blank Jupyter Notebook"`
<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/CreateNewNotebook2.png" height = "177" width="629"/>

* Select your kernel by clicking on the kernel picker in the bottom right of the status bar or by invoking the `"Notebook: Select Notebook Kernel"` command.
<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/KernelPicker.png" height = "600" width="960"/>


# Notebook Tour Guide
### Notebook Toolbar
<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/NotebookToolbar.png" height = "600" width="960"/>

### Cell Toolbar - Customizable via `Notebook: Cell Toolbar Location` setting 
<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/CellToolbar.png" height = "600" width="960"/>

### Kernel Picker 
<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/KernelPicker.png" height = "600" width="960"/>

### Language Picker 
<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/LanguagePicker.png" height = "600" width="960"/>

### Add code and markdown cells
<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/AddCells2.PNG" height = "600" width="960"/>

### Cell Execution 
<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/ExecuteCell.png" height = "600" width="960"/>

### Connect to a remote Jupyter server by clicking on the action in the bottom right of the status bar or by invoking the `"Jupyter: Specify local or remote Jupyter server for connections"` command. 
<img src="https://github.com/microsoft/vscode-jupyter/blob/main/images/Jupyter%20README/Connect%20to%20Remote%20Jupyter%20Server.png" height = "600" width="960"/>

### If you would like to opt-out of Native Notebooks:
* Open the command palette (Windows: Ctrl + Shift + P, iOS: Command + Shift + P) and select "Preferences: Open Settings (JSON)"
* Add the following code to your JSON settings: "jupyter.experiments.optOutFrom": ["NativeNotebookEditor"]
* Remove the following code from your workbench.editorAssociations section in your JSON settings:
```
{
      "viewType": "jupyter-notebook",
      "filenamePattern": "*.ipynb"
}
```
 
# The new and improved way

This page describes how intellisense works for notebooks (and the interactive window) when the following experiment is enabled:

```json
  "python.pylanceLspNotebooksEnabled": true
```

If that setting is false, the [old way](https://github.com/microsoft/vscode-jupyter/wiki/Intellisense-for-notebooks-(old-way)) is used instead.

# Table of Contents

[Overview](#Intellisense-Overview)

[Notebooks Architecture](#Intellisense-for-notebooks)

[Concatentation of the notebook cells](#Concatentation-of-the-notebook-cells)
   
[Understanding notebooks in the server](#Understanding-notebooks-in-the-server)

[Pylance can now understand notebooks](#pylance-can-now-understand-notebooks)

[Active interpreter?](#active-interpreter)

- [Custom API](#custom-api)

[Jupyter Kernel Completions](#Jupyter-kernel-completions)

[Troubleshooting](#troubleshooting)

- [Log Replay](#Pylance-log-replay-tool-old-mode)

# Intellisense Overview

[Intellisense](https://code.visualstudio.com/docs/editor/intellisense) in VS code works by sending [LSP](https://microsoft.github.io/language-server-protocol/specifications/specification-current/) requests to a separate process (well in most cases, see [this](https://code.visualstudio.com/api/language-extensions/overview) for more info)

Something like so:

![image](https://user-images.githubusercontent.com/19672699/150220701-d3b15911-8d73-460e-a891-dd9e77a70b8c.png)

# Intellisense for notebooks

Intellisense for notebooks works pretty much the same way but with each cell of a notebook being a text document:

![image](https://user-images.githubusercontent.com/19672699/150221197-4d90a758-e0b5-4983-b929-16f04b4afc97.png)

# Concatentation of the notebook cells

This poses a problem for the language server ([Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance)) because code from one cell can be referenced in another. 

Example:

![image](https://user-images.githubusercontent.com/19672699/150228696-bbe43a9e-c551-4898-b7f6-100948006f8f.png)

In that example, the pandas import crosses the cell boundary.

This means pylance cannot just analyze each cell individually.

# Understanding notebooks in the server

The solution was to have messages in the [LSP](https://microsoft.github.io/language-server-protocol/) to teach Pylance about notebooks:

| Message | When it is sent | What it's for |
|----|----|----|
|[DidOpenNotebookDocument](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#notebookDocument_didOpen) | On notebook open | Sends the cells and their contents on open |
|[DidChangeNotebookDocument](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#notebookDocument_didChange) | On moving, deleting or adding cells | For cell changes, moves, deletes, and adds |
|[DidSaveNotebookDocument](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#notebookDocument_didSave) | On notebook save | When the notebook is saved its relative path is established. This is necessary to determine location with respect to imports. |
|[DidCloseNotebookDocument](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#notebookDocument_didClose) | On notebook close | Server can clean up in memory state about the notebook. |


# Pylance can now understand notebooks

These 4 new messages means that pylance knows the relative order and contents of all of the cells in a notebook. Here's generally the sequence of events:

![image](https://user-images.githubusercontent.com/19672699/182486371-0a4aa716-5f55-47ed-9d1c-0c64d0b85389.png)

<!-- generated at mermaid.live 

sequenceDiagram

    participant VS Code
    participant Python
    participant Pylance
    autonumber
    VS Code->>Pylance:Initialize request
    activate Pylance
    Pylance->>VS Code:Initialize response (with notebookDocumentSync enabled)
    Pylance->>Python:Workspace configuration request
    Python->>Pylance:Workspace response (with `pythonPath`)
    note over VS Code:user opens notebook with 3 cells
    VS Code->>Pylance:notebookDocument/didOpen (with 3 cells, their contents, and order)
    note over Pylance:builds notebook representation
    note over VS Code:user types in cell 2
    VS Code->>Pylance:notebookDocument/didChange (cell 2's changes)
    note over Pylance:updates cell 2's representation

-->

From this pylance knows that:
- There are 3 cells 
- They belong to the notebook `foo.ipynb`

So if the notebook looked like so:

![image](https://user-images.githubusercontent.com/19672699/182486558-92107369-5b53-454e-be44-5abfb858aa58.png)

Internally pylance could have a concatenated document like so (pylance may or may not concat the cells):

```python
# Cell 1
import pandas as pd
# Cell 2
df = pd.read_csv('./data/test.csv')
# Cell 3
df.head()
```

# Active interpreter?

There's still one missing part in this design. How does pylance know what interpreter to use?

When Pylance is started, the Python extension tells it what the `pythonPath` is through the `workspace/configuration` message:

![image](https://user-images.githubusercontent.com/19672699/182487092-5ad940c0-beea-4c54-95f8-1b39766250f7.png)

But a notebook uses a kernel. The kernel isn't tied to the global `pythonPath`. 

### Custom API

To workaround this problem, pylance sends the `workspace/configuration` for every notebook opened.

The Python extension handles this message and then [asks](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/standalone/intellisense/notebookPythonPathService.node.ts#L47) if Jupyter knows the `pythonPath` for a URI. 

![image](https://user-images.githubusercontent.com/19672699/182487828-f512c489-5725-45bd-aed8-67cb6868faf9.png)

If Jupyter has a kernel active for a notebook, it returns the known `pythonPath` for that kernel.

# Jupyter kernel completions

There's another provider for intellisense for notebooks, the jupyter kernel itself. Jupyter provides a [completions](https://jupyter-client.readthedocs.io/en/stable/messaging.html#msging-completion) message that can provide completions at a code location.

### How this is combined with pylance

We [register](https://code.visualstudio.com/api/references/vscode-api#languages) a separate completion [provider](https://github.com/microsoft/vscode-jupyter/blob/main/src/standalone/intellisense/pythonKernelCompletionProvider.ts) that queries the jupyter kernel for completions. 

VS code calls into this completion provider when the user types (the same as all other completion providers, like the one the Python extension registered to talk to Pylance). 

There's a problem though. The Jupyter completions will end up being dupes of the pylance data. With the [old way](https://github.com/microsoft/vscode-jupyter/wiki/Intellisense-for-notebooks-(old-way)) of intellisense, the Jupyter extension had a direct connection to the pylance server and could eliminate dupes from the Kernel completions.

With the new way, [dupes](https://github.com/microsoft/vscode-jupyter/issues/11038) are currently not eliminated.

# Troubleshooting

Sometimes things go wrong with intellisense. And one of the most difficult parts of diagnosing these failures is reproing the problem. 

Pylance logs a lot of data about each document and their changes in this output window here:

![image](https://user-images.githubusercontent.com/19672699/182494278-a8a38f01-f0cb-458e-b514-c5a77fc1d98c.png)

This window is almost like a history window. It contains the state of a notebook and every change that was typed into it.

### Pylance log replay tool (old mode)

If you're in [old mode](https://github.com/microsoft/vscode-jupyter/wiki/Intellisense-for-notebooks-(old-way)), there's a separate language server output for each kernel path. Example:

![image](https://user-images.githubusercontent.com/19672699/182495011-c0328b61-0857-4cca-a931-e5cfa31fb32c.png)

You can ask the user to turn on full logging for this window with these settings: 

```
  "notebook-intellisense.logLevel": "Trace",
  "notebook-intellisense.trace.server.verbosity": "Verbose",
```

The output in this window constitutes the log of everything sent to the language server. We can use this to replay what happened to a notebook to try and recreate the state that caused a bug.

To replay the log:
- Save output of Pylance to a .log file
- Build Jupyter extension locally
- Create an empty notebook
- Name it the same as the notebook in the original issue (you can generally find the name in the cell URIs in the log)
- Run the `Jupyter (Dev): Replay Pylance Log` command
- Open the log you saved
- This should fill in all the cells that were in the original file. Path matters so you might have to replicate the user's path.
- Run the `Jupyter (Dev): Step Pylance Log` command over and over

Theoretically it will make all the edits to the notebook that the user made. (Edit : it doesn't work with newer VS code [because fragment URIs](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/standalone/intellisense/logReplayService.node.ts#L154) have changed, it uses this to compute indices)

### Adapting to new mode

The replay [tool](https://github.com/microsoft/vscode-jupyter/blob/main/src/standalone/intellisense/logReplayService.node.ts) understands `textDocument/didOpen` and `textDocument/didChange` events. If it was modified to understand the notebook messages, it could theoretically replay logs from customers in the 'new' mode for notebook intellisense without the fragment problems because the notebook messages should be enough to fully recreate the notebook.
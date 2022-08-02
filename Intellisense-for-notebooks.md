# Table of Contents

[Overview](#Intellisense-Overview)

[Notebooks Architecture](#Intellisense-for-notebooks)

[Concatentation of the notebook cells](#Concatentation-of-the-notebook-cells)
   
- [How does concatenation actually work](##How-does-concatenation-actually-work)

[Finding modules](#Finding-modules)
- [Notebooks complication](#Notebooks-complication)
- [Document Selectors and Documents](#Document-Selectors-and-Documents)
- [Middleware](#Middleware)
- - [Actual implementation](#Actual-implementation)

[Future changes](#Future-changes)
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

# New LSP Messages

The solution was changes to LSP:

| Message | When it is sent | What it's for |
|----|----|----|
|[DidOpenNotebookDocument](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#notebookDocument_didOpen) | On notebook open | Let's the server know what documents are part of a notebook so that they can be concatenated together |
|[DidChangeNotebookDocument](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#notebookDocument_didChange) | On moving, deleting or adding cells | Let's the server update its representation of the notebook cell order |
|[DidSaveNotebookDocument](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#notebookDocument_didSave) | On notebook save | When the notebook is saved its relative path is established. This is necessary to determine location with respect to imports. |
|[DidCloseNotebookDocument](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#notebookDocument_didClose) | On notebook close | Server can clean up in memory state about the notebook. |


# Pylance can now understand notebooks

These 4 new messages means that pylance knows the relative order of all of the cells in a notebook. Here's generally the sequence of events:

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
- Their order is 3, 1, 2

So if the notebook looked like so:

![image](https://user-images.githubusercontent.com/19672699/182486558-92107369-5b53-454e-be44-5abfb858aa58.png)

Internally pylance could have a concatenated document like so:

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

When Pylance is started, the Python extension tells it what the `pythonPath` is:

[picture of pylance and python extension]

But a notebook uses a kernel. The kernel isn't tied to the global `pythonPath`. 

### Custom API

To workaround this problem, a custom message is sent from Pylance : `foobar`

The Python extension handles this message and then [asks](jupyter extension location) if it knows the `pythonPath` for a URI. 

[picture of jupyter with pylance and python]

If Jupyter has a kernel active for a notebook, it returns the known `pythonPath` for that kernel.

# Tooling 

Sometimes things go wrong with intellisense. And one of the most difficult parts of diagnosing these failures is reproing the problem. 

Pylance logs a lot of data about 
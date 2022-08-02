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

- message 1
- message 2

# Pylance can now understand notebooks
# Pylance still needs the active interpreter per notebook
# Tooling 
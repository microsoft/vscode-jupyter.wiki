# Table of Contents

[Overview](https://github.com/microsoft/vscode-jupyter/wiki/Intellisense-for-notebooks#Intellisense-Overview)
[Notebooks Architecture](https://github.com/microsoft/vscode-jupyter/wiki/Intellisense-for-notebooks#Intellisense-for-notebooks)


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

The solution was to concatenate the cells in order.

This changes the original architecture to something like so:

![image](https://user-images.githubusercontent.com/19672699/150229510-a876c019-f425-45e4-b0af-5bdb7484a4dc.png)

## How does concatenation actually work

Concatenation is mostly just a raw concat of all of the contents of each cell on top of each other. Then the concat document has functions to map back and forth between the original cells and the concatenated contents. 

Code for this can be found [here](https://github.com/microsoft/lsp-notebook-concat/blob/main/src/notebookConcatDocument.ts)

Here's an [example](https://github.com/microsoft/vscode-jupyter-lsp-middleware/blob/241b7b225877c658171d29f4b58966823e7f9fd6/src/node/notebookMiddlewareAddon.ts#L365) of using it:
```typescript
public async provideReferences(
        document: vscode.TextDocument,
        position: vscode.Position,
        options: {
            includeDeclaration: boolean;
        },
        token: vscode.CancellationToken,
        _next: protocol.ProvideReferencesSignature
    ) {
        const client = this.getClient();
        if (this.shouldProvideIntellisense(document.uri) && client) {
            const documentId = this.asTextDocumentIdentifier(document);
            const newDoc = this.converter.toConcatDocument(documentId);
            const newPos = this.converter.toConcatPosition(documentId, position);
            const params: protocol.ReferenceParams = {
                textDocument: newDoc,
                position: newPos,
                context: {
                    includeDeclaration: options.includeDeclaration
                }
            };
            const result = await client.sendRequest(protocolNode.ReferencesRequest.type, params, token);
            const notebookResults = this.converter.toNotebookLocations(result);
            return client.protocol2CodeConverter.asReferences(notebookResults);
        }
    }
```

That is the handler for the [references](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_references) LSP request.

It is
- translating the incoming cell uri into a concat document
- translating the incoming cell position into a concat document
- sending the request using the concat data
- translating the results back into a cell uri

# Kernel vs Interpreter

When pylance starts up, it is passed an [interpreter](https://docs.python.org/3/tutorial/interpreter.html) that defines what [modules](https://docs.python.org/3/tutorial/modules.html) are installed. For example, in this example, pylance is running with my Python 3.10 environment which is missing scikit-learn:

![image](https://user-images.githubusercontent.com/19672699/150232744-686a2e3c-8ccc-4316-8251-cb0a98b2a61e.png)

For python files, this interpreter is determined in the bottom left of VS code:

![image](https://user-images.githubusercontent.com/19672699/150232898-9ee571a7-b9cc-4edb-9a19-29339004c3e0.png)

That interpreter is used by pylance to determine where it will find all of the modules it checks. So in this example, the window's 3.10 64 bit environment does not have the module 'scikit-learn'

## Notebooks interpreter

Notebooks don't have a 'global' interpreter, but rather a 'kernel' that is used to run the code. This kernel is almost always associated with a python interpreter.

![image](https://user-images.githubusercontent.com/19672699/150233034-247d976d-cb80-4a15-ba91-8baccd5a232a.png)

This interpreter is what we need to pass to pylance so it can find the correct modules.

This complicates how pylance is started. 

For a normal python file, this is how things are started:

![image](https://user-images.githubusercontent.com/19672699/150233447-ba71c0c3-ac05-4529-a6d2-016159b21d19.png)
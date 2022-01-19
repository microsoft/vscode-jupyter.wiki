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

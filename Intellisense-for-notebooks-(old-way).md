# *Deprecated*

This page describes the _old way_ that notebook intellisense worked. It's used if the `python.pylanceLspNotebooksEnabled` setting is `false`.

Once this experiment is pushed out to 100%, the following code could be eliminated:

- [src/standalone/intellisense/fileBasedCancellationStrategy.node.ts](https://github.com/microsoft/vscode-jupyter/blob/main/src/standalone/intellisense/fileBasedCancellationStrategy.node.ts) - only used for custom pylance servers
- [src/standalone/intellisense/fileBasedCancellationStrategy.node.ts](https://github.com/microsoft/vscode-jupyter/blob/main/src/standalone/intellisense/intellisenseProvider.node.ts) - sets up the custom middleware pieces
- [src/standalone/intellisense/languageServer.node.ts](https://github.com/microsoft/vscode-jupyter/blob/main/src/standalone/intellisense/fileBasedCancellationStrategy.node.ts) - starts the custom pylance servers
- [vscode-python/src/client/activation/languageClientMiddleware.ts](https://github.com/microsoft/vscode-python/blob/ed6f4eb7be9a58c85a11a5f0ea404741613a0f4e/src/client/activation/languageClientMiddleware.ts#L12) - creates a middleware that 'hides' requests for notebook cells.

***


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

# Finding modules

When pylance starts up, it is passed an [interpreter](https://docs.python.org/3/tutorial/interpreter.html) that defines what [modules](https://docs.python.org/3/tutorial/modules.html) are installed. In this example, pylance is running with a Python 3.10 environment that is missing scikit-learn:

![image](https://user-images.githubusercontent.com/19672699/150232744-686a2e3c-8ccc-4316-8251-cb0a98b2a61e.png)

For python files, this interpreter is set at the bottom left of VS code:

![image](https://user-images.githubusercontent.com/19672699/150232898-9ee571a7-b9cc-4edb-9a19-29339004c3e0.png)

That interpreter is used by pylance to determine where it will find all of the modules it checks. So in this example, the window's 3.10 64 bit environment does not have the module 'scikit-learn'

## Notebooks complication

Notebooks don't have a 'global' interpreter, but rather a 'kernel' that is used to run the code. This kernel is almost always associated with a python interpreter.

![image](https://user-images.githubusercontent.com/19672699/150233034-247d976d-cb80-4a15-ba91-8baccd5a232a.png)

This interpreter is what we need to pass to pylance so it can find the correct modules.

This complicates how pylance is started. 

For a normal python file, this is how things are started:

![image](https://user-images.githubusercontent.com/19672699/150233447-ba71c0c3-ac05-4529-a6d2-016159b21d19.png)

For a notebook, we can't use the global interpreter, but rather we start a pylance server per kernel in use:

![image](https://user-images.githubusercontent.com/19672699/150237363-d3700808-7acb-48ca-829e-81e6c69ff40c.png)

This is necessary because each pylance needs to have a separate 'interpreter' to use to search for modules.

This means there are now 4 pylance servers running. 
- 1 for the python extension to handle python files
- 3 for each notebook that is opened with a different kernel

## Document Selectors and Documents

Having multiple language servers running would usually mean each server was assigned to a specific [document selector](https://code.visualstudio.com/api/references/document-selector), otherwise you'd end up with duplicate results for say hover or completion.

However that's not the case. That's because of limitations in how selectors are specified. 

- The can specify a scheme, a language, or a pattern match
- They cannot run logic (they're static)
- They cannot exclude things

The python extension's selector is basically ```"language": "python"``` and the jupyter extension's selector is basically ```"scheme":"vscode-notebook-cell"```, then how do we resolve the duplicates?

Both extensions use something called [middleware](https://github.com/microsoft/vscode-languageserver-node/blob/131e85da4545ef68f6b491373a3fa7b4951d9533/client/src/common/client.ts#L604).

## Middleware

The [VS Code language client](https://github.com/microsoft/vscode-languageserver-node) npm module is a library for talking to LSP enabled language servers. Both the Python Extension and the Jupyter extension use it in order to send messages to pylance. The library allows for the creation of a 'Middleware' object that can listen to any LSP request before it is sent to the server.

This provides an opportunity to filter messages based on the outbound document URI. Meaning we can eliminate duplicates in the example above.

- Python extension lets all non notebook requests go through normally and swallows notebook requests (handling the negative case that selectors can't handle)
- Jupyter extension has one middleware started per kernel. Each middleware piece swallows all requests not notebook related and checks if the request matches the kernel on a server. (handling the 'function' check for a selector)

This diagram shows a request for a specific notebook cell:

![image](https://user-images.githubusercontent.com/19672699/150238168-5a6ed2dc-8d6f-4dc2-ad39-312420f60131.png)

### Actual implementation

The middleware that makes these decisions can be found 
- [Here](https://github.com/microsoft/vscode-jupyter-lsp-middleware/blob/241b7b225877c658171d29f4b58966823e7f9fd6/src/node/hidingMiddlewareAddon.ts#L92) for python
- [Here](https://github.com/microsoft/vscode-jupyter-lsp-middleware/blob/241b7b225877c658171d29f4b58966823e7f9fd6/src/node/pylanceMiddlewareAddon.ts#L107) for jupyter

Jupyter's mutliplexing code for picking which pylance server to be run can be found [here](https://github.com/microsoft/vscode-jupyter/blob/d712c974bbc49d4c65790c8d24a65994bd5e8173/src/client/datascience/notebook/intellisense/intellisenseProvider.ts#L25).

# Future changes

Having 4 pylance servers running at the same time is rather redundant and a waste of CPU so we'd like to eliminate this need. In order to do that, Pylance would have to support a custom message indicating that certain URIs have different interpreters. 

If that were to happen, we wouldn't need any middleware layers at all. Pylance would just handle all requests for all python files, and the jupyter extension would just need to pass a message indicating certain cells use a different interpreter.
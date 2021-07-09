The notebook/interactive window language features are driven by a language client middleware:

* create concat document when receiving notebook or cell text document open event
* pass the concat document (which is a `TextDocument`) to language server
* when receiving diagnostics/hover/completion results, map them from concat document position to cell document position.
* close/clear concat document when notebook or all cells are deleted

![notebook-lsp-middleware](https://user-images.githubusercontent.com/876920/125120040-bde49800-e0a6-11eb-9b73-9c38988f5edf.png)

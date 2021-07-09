The notebook language features are driven by a language client middleware:

* create concat document when receiving notebook or cell text document open event
* pass the concat document (which is a `TextDocument`) to language server
* 

![notebook-lsp-middleware](https://user-images.githubusercontent.com/876920/125120040-bde49800-e0a6-11eb-9b73-9c38988f5edf.png)

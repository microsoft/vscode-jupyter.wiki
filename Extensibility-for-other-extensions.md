# Extensibility Points

The ms-toolsai.jupyter extension has a number of extensibility points for external partners to interface with. The definition of these extensibility points can be found here:


[Api.ts](https://github.com/microsoft/vscode-jupyter/blob/master/src/client/api.ts#L20)

Some of the sub parts of that API are described in more detail below.

## Datascience:registerRemoteServerProvider

This api is called by an external extension to register a remote Jupyter server URI provider. This provider has the capability to inject UI into this command here:

![azure compute example](https://user-images.githubusercontent.com/19672699/86057203-967ada00-ba13-11ea-80eb-aebb2a24c361.png)

(in that example, the Azure Compute entry was added).

When implementing the ```IJupyterUriQuickPicker```, you have a number of responsibilities:

1. Add a ```jupyterRemoteServerProvider``` to your package.json ```contributes``` section. Like so:
```
	"contributes": {
		"jupyterRemoteServerProvider": []
	},

```
2. Call ```registerRemoteServerProvider``` in your extension's ```activate``` function.
2. Provide an entry point for the dialog above. You do this with the call to ```getQuickPickEntryItems```. 
2. Provide ```handleQuickPick```. This function is called if the user picks one of your entries you provided in ```getQuickPickEntryItems```.
2. ```handleQuickPick``` can put up more UI to ask the user to pick from a number of choices. Its end result should be a handle to a choice or 'back'. That handle is a string value that will be used later to identify the choices the user made in your UI.
2. ```getServerUri``` should be able to take a handle returned from ```handleNextSteps``` and provide an authorization header and a URL for final connection to a Jupyter server. At this point you might ask for a user name/password.

An example of implementing ```IJupyterUriQuickPicker``` can be found here:

[Example extension](https://github.com/microsoft/vscode-jupyter/blob/master/src/src/test/datascience/extensionapi/exampleextension/ms-ai-tools-test/src/serverPicker.ts)

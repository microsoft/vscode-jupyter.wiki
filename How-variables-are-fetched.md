This page describes the variable viewer and how it fetches data from the kernel.

# Variable viewer creation

The variable viewer is a custom webview registered in the Jupyter extension's package.json:

![image](https://user-images.githubusercontent.com/19672699/183220892-b1925356-0493-41e0-9c02-690dac192cd9.png)

Those entries in the package.json are picked up when the extension [registers](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/webviews/extension-side/variablesView/variableViewActivationService.ts#L19) the variable view type.

The registration is then handled by a [VariableView](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/webviews/extension-side/variablesView/variableView.ts#L42) which eventually uses the [html](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/platform/webviews/webview.ts#L143) method on a webview to load some react code for the UI.

[sequence diagram of creation sequence]

# Variable viewer UI



- Describe messages in use
- Show refresh cycle
- Describe how they're fetched from kernel
- Describe how they're fetched from the debugger
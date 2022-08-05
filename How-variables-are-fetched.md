This page describes the variable viewer and how it fetches data from the kernel.

# Variable viewer creation

The variable viewer is a custom webview registered in the Jupyter extension's package.json:

![image](https://user-images.githubusercontent.com/19672699/183220892-b1925356-0493-41e0-9c02-690dac192cd9.png)

Those entries in the package.json are picked up when the extension [registers](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/webviews/extension-side/variablesView/variableViewActivationService.ts#L19) the variable view type.

The registration is then handled by a [VariableView](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/webviews/extension-side/variablesView/variableView.ts#L42) which eventually uses the [html](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/platform/webviews/webview.ts#L143) property on a webview to load some react code for the UI.

![image](https://user-images.githubusercontent.com/19672699/183222512-4da2fd36-4376-4b1e-b369-e951ac8986e2.png)

<!-- Sequence diagram from mermaid.live 

sequenceDiagram

    participant VS Code
    participant VariableViewActivationService
    participant VariableViewProvider
    participant VariableView
    participant WebviewViewHost
    participant WebviewViewProvider
    participant WebviewView
    autonumber
    VariableViewActivationService->>VS Code:registerWebviewProvider
    note over VS Code:user opens variable view
    VS Code->>VariableViewProvider:resolveWebviewView
    VariableViewProvider->>VariableView:create
    VariableView->>WebviewViewHost:super()
    VariableViewProvider->>VariableView:load(webviewView)
    VariableView->>WebviewViewProvider:create
    WebviewViewProvider->>WebviewView:create
    note over WebviewView:set html for passed in Webview
-->

# Variable viewer UI

The variable viewer [UI](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/webviews/webview-side/variable-view/index.tsx) is a react control that hosts a [react-data-grid](https://www.npmjs.com/package/react-data-grid) control that does our rendering. 

It's actually split into two parts:

### Variable View Panel

The main entry [point](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/webviews/webview-side/variable-view/variableViewPanel.tsx#L119) is a panel that hosts an inner `VariableExplorer`. This outer panel was created so that we might continue to host the inner `VariableExplorer` elsewhere.

### Variable Explorer

The inner part actually hosts the [react-data-grid](https://www.npmjs.com/package/react-data-grid). 

The internal state of the control (variables, rows, columns, etc) is stored in a [redux](https://react-redux.js.org/introduction/getting-started) [store](https://react-redux.js.org/tutorials/quick-start#create-a-redux-store). We use a set of messages (or actions) to modify the state of the variable viewer store:

| Message | When it fires | What it does |
|----|----|----|
| [GET_VARIABLE_DATA](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/webviews/webview-side/interactive-common/redux/reducers/types.ts#L55) | [Rendering the name column](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/webviews/webview-side/interactive-common/variableExplorer.tsx#L334) of any row in the grid will force a refresh for the current page of variables with this message | The [response](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/messageTypes.ts#L52) from this message contains a page of data for the variable viewer to display |
| [ForceVariableRefresh](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/messageTypes.ts#L56) | Fired by multiple actions on the extension side - cell executes, variable explorer pane activates, kernel restarts, debugger steps | Increments `refreshCount` in the store and then sends a [GetVariableRequest](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/messageTypes.ts#L51) to the extension side code |
| [GetVariablesResponse](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/messageTypes.ts#L52) | Extension side sends this in response to any request for data | It updates the list of rows stored in the redux store |

- Show refresh cycle
- Describe how they're fetched from kernel
- Describe how they're fetched from the debugger
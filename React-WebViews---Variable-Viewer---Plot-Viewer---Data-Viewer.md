# Summary
The Jupyter Extension provides three different [WebViews](https://code.visualstudio.com/api/extension-guides/webview) that are used for showing live Jupyter variables, saving and viewing of plots, and viewing of dataframe like objects.

## WebView basics

The webviews that we host are based around a couple of base classes. These classes have both Panel and View versions. This is due to differences in the VS Code API for a webview hosted as a view (Data Viewer / Plot Viewer) and webviews hosted as a panel (Variable Viewer).

[Webview](https://github.com/microsoft/vscode-jupyter/blob/d2436de2c02e98dc2794b8908078b022697d71eb/src/platform/webviews/webview.ts) => WebviewView / WebviewPanel
The webview class provides a light wrapper over the core VS Code webview classes. They handle [loading the scripts](https://github.com/microsoft/vscode-jupyter/blob/d2436de2c02e98dc2794b8908078b022697d71eb/src/platform/webviews/webview.ts#L137) for the view as well as generating the base HTML for the webview.

[WebviewHost] => WebviewViewHost / WebviewPanelHost

## WebView building

## Variable Viewer

## Plot Viewer

## Data Viewer

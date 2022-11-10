# Summary
The Jupyter Extension provides three different [WebViews](https://code.visualstudio.com/api/extension-guides/webview) that are used for showing live Jupyter variables, saving and viewing of plots, and viewing of dataframe like objects.

## WebView basics

The webviews that we host are based around a couple of base classes. These classes have both Panel and View versions. This is due to differences in the VS Code API for a webview hosted as a view (Data Viewer / Plot Viewer) and webviews hosted as a panel (Variable Viewer).

[Webview](https://github.com/microsoft/vscode-jupyter/blob/d2436de2c02e98dc2794b8908078b022697d71eb/src/platform/webviews/webview.ts) => WebviewView / WebviewPanel
The Webview class provides a light wrapper over the core VS Code webview classes. They handle [loading the scripts](https://github.com/microsoft/vscode-jupyter/blob/d2436de2c02e98dc2794b8908078b022697d71eb/src/platform/webviews/webview.ts#L137) for the view as well as generating the base HTML for the webview.

[WebviewHost](https://github.com/microsoft/vscode-jupyter/blob/0edd4a15feeb717a9f9ef2c9f7e20e7d372b1f2f/src/platform/webviews/webviewHost.ts) => WebviewViewHost / WebviewPanelHost
The WebviewHost class is the base class that our viewers are built off of. Manages initialization and messaging of the actual webview.

## WebView building

The WebViews are built using a separate build process from the main extension compilation. 
<img width="712" alt="image" src="https://user-images.githubusercontent.com/812783/201143984-b34bb724-6587-4e08-b62b-bb5976b797bd.png">

The base webpack file for viewer building is located [here](https://github.com/microsoft/vscode-jupyter/blob/70dc27d55c95cb81bfd32a6505b7fb357bfe624e/build/webpack/webpack.datascience-ui.config.builder.js#L23).

## React / Redux

The initial implementation of notebooks in VS Code was all based on webviews which contained the full notebook UI in React + Redux for state management. The Plot Viewer and Data Viewer are both separate React controls that didn't participate in the full Redux store. When Variable Viewer was moved into a separate webview panel it maintained the Redux store from the old webview notebooks, so it maintains a lot of Redux overhead for providing its functionality.

The webview source files are all located in the [webview/webview-side](https://github.com/microsoft/vscode-jupyter/tree/70dc27d55c95cb81bfd32a6505b7fb357bfe624e/src/webviews/webview-side) folder in the source tree.

## Variable Viewer

<img width="926" alt="image" src="https://user-images.githubusercontent.com/812783/201151499-4bbc5c4f-8e71-4020-afe5-234f1a13ec25.png">

The variable viewer provides an overview of the current variables active in the Jupyter session. The view is hosted in a panel and will update when the current active notebook or interactive window is changes.

### Variable Fetching
To get variables the variable view needs to call back to the [extension side for getting variable values](https://github.com/microsoft/vscode-jupyter/blob/6674405a67568c49b622658734e6fc51b8e95a09/src/kernels/variables/kernelVariables.ts). 

The flow of messages from the webview side can be best seen by looking at the [handleRequest](https://github.com/microsoft/vscode-jupyter/blob/6674405a67568c49b622658734e6fc51b8e95a09/src/webviews/webview-side/interactive-common/redux/reducers/variables.ts#L57) and [handleResponse](https://github.com/microsoft/vscode-jupyter/blob/6674405a67568c49b622658734e6fc51b8e95a09/src/webviews/webview-side/interactive-common/redux/reducers/variables.ts#L192) reducers. Note in these functions that the state needs to track both the current execution count and a refresh count that can be used to refresh the variable view even when the execution count remains the same.

### UI
The UI for the variable explorer is based around Adazzle [react-data-grid](https://www.npmjs.com/package/react-data-grid) seen [here](https://github.com/microsoft/vscode-jupyter/blob/6674405a67568c49b622658734e6fc51b8e95a09/src/webviews/webview-side/interactive-common/variableExplorer.tsx#L15). Full variable count is fetched from the start, but variable values are pulled in in pages as the list is scrolled down.

## Plot Viewer

When running a notebook plots in the output will have a button on the output to expand those images into the Plot Viewer. The Plot Viewer provides a more convenient place to pan / zoom / view / save images in associated notebooks.

### Opening in Plot Viewer

<img width="792" alt="image" src="https://user-images.githubusercontent.com/812783/201165240-87d59c88-8bca-4bef-b5c3-152d9eca753a.png">

In kernel execution when output is detected as PNG or SVG a special attribute to indicate that this output is openable in the plot viewer is added [here](https://github.com/microsoft/vscode-jupyter/blob/6674405a67568c49b622658734e6fc51b8e95a09/src/kernels/execution/helpers.ts#L268). This metadata ties back to the vscode-notebook-renderer extension which in [render.tsx](https://github.com/microsoft/vscode-notebook-renderers/blob/9c512cf7b32e7292a65ee8c6c886e7836e4421d9/src/client/render.tsx#L88) checks for this attribute and adds the icon to support opening in the plot viewer. When the button is clicked the renderer [calls back to the extension](https://github.com/microsoft/vscode-notebook-renderers/blob/9c512cf7b32e7292a65ee8c6c886e7836e4421d9/src/client/render.tsx#L119) to open that given output id in the plot viewer.

### Plot Viewer UI

<img width="895" alt="image" src="https://user-images.githubusercontent.com/812783/201166699-ef301c58-f44b-49a1-8b70-de461dd9c480.png">

The Plot Viewer has two main UI components. The [SvgList](https://github.com/microsoft/vscode-jupyter/blob/6674405a67568c49b622658734e6fc51b8e95a09/src/webviews/webview-side/react-common/svgList.tsx) is the set of plot thumbnail selectors on the top of the control. And [SvgViewer](https://github.com/microsoft/vscode-jupyter/blob/6674405a67568c49b622658734e6fc51b8e95a09/src/webviews/webview-side/react-common/svgViewer.tsx) is the main control showing the selected plot along with controls for viewing. The plot control uses the npm components [react-svgmt](https://www.npmjs.com/package/react-svgmt) for SVG loading and [react-svg-pan-zoom](https://www.npmjs.com/package/react-svg-pan-zoom) for the main viewer control. 


## Data Viewer

The Data Viewer is a React control hosted in a webview that provides a way to view and filter dataframe like info.

<img width="1156" alt="image" src="https://user-images.githubusercontent.com/812783/201155254-5572a08e-6ec0-462c-b3e8-419a5ee8d6a7.png">

You can launch the data frame view from a value in the variable view or from the python debugger when debugging a .py file.

<img width="718" alt="image" src="https://user-images.githubusercontent.com/812783/201155408-2e89a67f-3294-4670-9fe8-c085f70e4b6d.png">
<img width="1034" alt="image" src="https://user-images.githubusercontent.com/812783/201155823-64f2e7ca-146d-46dd-81d5-e68e3e27005b.png">

Note: The connection to the debug variables menu is a bit separate from normal extension flow. It's best tracked by starting from the debug variable menu contribution [here](https://github.com/microsoft/vscode-jupyter/blob/050aa8c693dd74f91ff160ea9b321487efedc37f/package.json#L1466).

The main control being used in the Data Viewer is the React [slickgrid](https://www.npmjs.com/package/slickgrid) grid component. For larger dataframes the control can fetch data in chunks so the handler [here](https://github.com/microsoft/vscode-jupyter/blob/050aa8c693dd74f91ff160ea9b321487efedc37f/src/webviews/webview-side/data-explorer/mainPanel.tsx#L344) is a good place to look at row chunk messages incoming from the extension side and being put into the grid rows. On the extension side you can see the matching function for fetching row chunks [here](https://github.com/microsoft/vscode-jupyter/blob/050aa8c693dd74f91ff160ea9b321487efedc37f/src/webviews/extension-side/dataviewer/jupyterVariableDataProvider.ts#L146) in the JupyterVariableDataProvider. The slickgrid has a number of customizations for things like sorting / filtering and keyboard navigation contained in the [reactSlickGrid.tsx file](https://github.com/microsoft/vscode-jupyter/blob/70dc27d55c95cb81bfd32a6505b7fb357bfe624e/src/webviews/webview-side/data-explorer/reactSlickGrid.tsx).
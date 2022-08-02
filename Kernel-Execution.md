This page describes what happens when we execute a cell in a notebook (or interactive window).

### Sequence Diagram
[![](https://user-images.githubusercontent.com/19672699/182199339-dc8d224d-9831-42da-8c68-6af5e10e4bdd.png)](https://user-images.githubusercontent.com/19672699/182199339-dc8d224d-9831-42da-8c68-6af5e10e4bdd.png)

<!-- Generated at mermaid.live

sequenceDiagram

    participant VS Code
    participant VSCodeNotebookController
    participant KernelConnector
    participant Kernel
    participant KernelExecution
    participant CellExecutionQueue
    participant CellExecution
    participant CellExecutionMessageHandler
    participant IPython
    autonumber
    VS Code->>VSCodeNotebookController:handleExecute
    VSCodeNotebookController->>VS Code:create NotebookCellExecution
    VSCodeNotebookController->>KernelConnector:connect
    KernelConnector->>+Kernel:create
    Kernel->>+KernelExecution:create
    VSCodeNotebookController->>KernelExecution:executeCell
    KernelExecution->>CellExecutionQueue:getOrCreate
    KernelExecution->>CellExecutionQueue:queue execution
    CellExecutionQueue->>CellExecutionQueue:run items in queue
    CellExecutionQueue->>CellExecution:executeCell
    VS Code->>CellExecution:get NotebookCellExecution
    CellExecution->>VS Code:NotebookCellExecution start
    note over VS Code:Cell starts spinning
    CellExecution->>IPython:requestExecute
    IPython->>CellExecution:future
    note over IPython:kernel starts executing
    CellExecution->>CellExecutionMessageHandler:registerListener (all kernel messages)
    loop until request.done promise completes
        IPython->>CellExecutionMessageHandler:IOPub Message
        CellExecutionMessageHandler->>CellExecutionMessageHandler:Convert message to output
        CellExecutionMessageHandler->>VS Code:add to NotebookExecution outputs
        note over VS Code:output appears
    end
    note over CellExecution:request done promise completes
    CellExecution->>VS Code:NotebookCellExecution end
    note over VS Code:Cell stops spinng
    
-->

### Controller and NotebookExecution

The first step is VS code calling into the handler (`handleExecute` in the diagram above) passed into the [createNotebookController](https://github.com/microsoft/vscode/blob/21504708043941c1e9e45b7d0892a9a8a03470d7/src/vscode-dts/vscode.d.ts#L13823) function. This is the Jupyter Extension's main entry point to execution (Interactive Window is similar, but instead of the VS code calling into the controller, the IW does it itself)

This cell execution goes into a queue of executions (in case multiple cells are run at the same time). The queue then processes the first item in the list and uses that cell to find and start the [NotebookCellExecution](https://github.com/microsoft/vscode/blob/21504708043941c1e9e45b7d0892a9a8a03470d7/src/vscode-dts/vscode.d.ts#L13579). This tells VS code the cell is starting to execute. 

Once the spinner is running on the cell, the actual [execution](https://github.com/microsoft/vscode-jupyter/blob/5ff36bf0ed340195d671e5abd283d8a8c9700c9e/src/kernels/execution/cellExecution.ts#L322) is started. This makes a [requestExecute](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html#requestexecute) on the actual kernel.

### What happens in IPython

The [requestExecute](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html#requestexecute) made by the typescript code travels to the IPython kernel through a [zeromq](https://zeromq.org/) socket.

IPython is setup like so:

![image](https://user-images.githubusercontent.com/19672699/182465954-e4e53ea6-5f53-4a92-88a2-8afbe4de3f4a.png)

<!-- sequence diagram code:
sequenceDiagram

    participant Tornado
    participant IPyKernel
    participant IPython
    autonumber
    IPyKernel->>Tornado:start listening on zeromq port
    loop listening for ZMQ messages
        Tornado->>IPyKernel:`requestExecute` message received
        IPyKernel->>IPython:runCell
        IPython->>Tornado:send `output` messages
    end
    

-->

There's a [Tornado](https://github.com/tornadoweb/tornado) server listening on the opened ports. It handles the `requestExecute` message and forwards it to the IPyKernel module.

IPyKernel then turns the `requestExecute` into a [run_cell](https://github.com/ipython/ipython/blob/63cb21b62de3bbae68b5504ede57946133eecbbc/IPython/core/interactiveshell.py#L2752) request on IPython. 

`run_cell` then [compiles](https://github.com/ipython/ipython/blob/63cb21b62de3bbae68b5504ede57946133eecbbc/IPython/core/interactiveshell.py#L2996) the code and [evals](https://github.com/ipython/ipython/blob/63cb21b62de3bbae68b5504ede57946133eecbbc/IPython/core/interactiveshell.py#L3261) it one AST node at a time. 

### IOPub Message - output

The next step is messages coming back for things like ```print("foo")```.

How do these messages get generated?

A number of ways:
- [stdout](https://github.com/ipython/ipykernel/blob/cac560af411cd6725c61442de5556cb3d2fe9516/ipykernel/kernelapp.py#L456) is replaced with a custom stream 
- A [display hook](https://docs.python.org/3/library/sys.html#sys.displayhook) is [added](https://github.com/ipython/ipykernel/blob/cac560af411cd6725c61442de5556cb3d2fe9516/ipykernel/kernelapp.py#L475) so that just running a line with an object will print
- Explicit [display](https://ipython.readthedocs.io/en/stable/api/generated/IPython.display.html?highlight=display#functions) calls made by different packages. For example, matplotlib does [this](https://ipython.readthedocs.io/en/stable/config/integrating.html?highlight=display#custom-methods) to generate plots.

All of those ways will generate different [messages](https://jupyter-client.readthedocs.io/en/stable/messaging.html#messages-on-the-iopub-pub-sub-channel) as the code executes

<!-- Generated with mermaid.live

sequenceDiagram

    participant Jupyter Extension
    participant IPython
    autonumber
    Jupyter Extension->>IPython:execute 'print(4)'
    IPython->>IPython:compile and eval `print(4)`
    note over IPython:print writes to stdout
    note over IPython:stdout is redirected to custom OutStream
    IPython->>Jupyter Extension:'stream' message with `4`
    Jupyter Extension->>IPython:execute 'myobj'
    IPython->>IPython:compile and eval `myobj`
    note over IPython:myobj __repr__ is redirected with sys.displayhook
    note over IPython:custom displayhook sends message
    IPython->>Jupyter Extension:'execute_result' message with `myobj __repr__ results`
    Jupyter Extension->>IPython:execute 'matplotlib.show(p)'
    IPython->>IPython:compile and eval `matplotlib.show(p)`
    note over IPython:matplotlib uses IPython.display to generate html data
    IPython->>Jupyter Extension:'display_data' message with `<img/>` tag

-->

![image](https://user-images.githubusercontent.com/19672699/182459288-b9ec0d8e-8c0d-484a-97e1-03a01e2d0af6.png)

### Execution result translation

The messages sent back from `IPython` contain the output we need to display in the notebook. Here's an example of an output:

```json
{
  "output_type": "stream",
  "name": "stdout",
  "text": "1\n2\n3\nd:\\Source\\Testing\\Testing_3\\manualTestFile.py\n",
}
```

VS code does not accept this raw json though, so we go through a translation to what VS code uses. This happens in the [CellExecutionMessageHandler](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/kernels/execution/cellExecutionMessageHandler.ts#L477) in the sequence diagram.

It uses the VS code NotebookCellOutputItem to convert the Jupyter format output into VS code output:

```typescript
	export class NotebookCellOutputItem {
		static text(value: string, mime?: string): NotebookCellOutputItem;
		static json(value: any, mime?: string): NotebookCellOutputItem;
		static stdout(value: string): NotebookCellOutputItem;
		static stderr(value: string): NotebookCellOutputItem;
		static error(value: Error): NotebookCellOutputItem;
		constructor(data: Uint8Array, mime: string);
	}
```

So in the example above, it would do something like so:

```typescript
   // Use stdout helper to generate NotebookCellOutputItem from the text
   const item = NotebookCellOutputItem.stdout(output.text);
   // Add item to a new output
   const output = new NotebookCellOutput([item]);
   // Add output into the current cell execution. This is what gets the output to show up
   currentExecution.appendOutput([output]);
```
#### Why the weird 'stream' output_type

You might be asking yourself why there's a 'stream' type. This is so the NotebookCellOutput can behave like a stdout stream. In stream mode, the text is continually concatenated onto the same output item. Meaning if we get a whole bunch of stream outputs, they all just end up in one output section in the notebook.

'Text' output is different. It would show up as unique outputs in the notebook. 

### How renderers fit in

Notebook [Renderers](https://code.visualstudio.com/api/extension-guides/notebook#notebook-renderer) are extra javascript that runs in order to display specific [MIME types](https://docs.jupyter.org/en/latest/reference/mimetype.html). A MIME type is just a string representing the type of some data. In the previous example, the MIME type is 'application/vnd.code.notebook.stdout'. Each NotebookCellOutput has a MIME type associated with it.

Each NotebookCellOutput then lets the user pick which renderer to run:

![image](https://user-images.githubusercontent.com/19672699/182468787-6538daa7-c4de-4fbc-bc91-f9199e09347b.png)

![image](https://user-images.githubusercontent.com/19672699/182468857-d4c2b9df-96e1-460b-9f88-23104c111838.png)

We have renderers for the following MIME type:

| MIME Type | Renderer Source | What it renders |
|----|----|----|
| application/vnd.jupyter.widget-view+json | [Source](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/webviews/webview-side/ipywidgets/renderer/index.ts) | [IPyWidgets](https://github.com/microsoft/vscode-jupyter/wiki/Component:-IPyWidgets) |
| application/vnd.code.notebook.error | [Source](https://github.com/microsoft/vscode-jupyter/blob/2adefe9614c3e95234573ddfdbff4689b09e5859/src/webviews/webview-side/error-renderer/index.ts#L1) | Custom error handling so we can eliminate ansi escaping with colors that aren't supported and provide links to click to jump to stack frames |
| image/gif, image/png, image/jpeg, image/svg+xml, application/geo+json, application/vdom.v1+json, application/vnd.dataresource+json,                application/vnd.plotly.v1+json, application/vnd.vega.v2+json, application/vnd.vega.v3+json, application/vnd.vega.v4+json,      application/vnd.vega.v5+json, application/vnd.vegalite.v1+json, application/vnd.vegalite.v2+json, application/vnd.vegalite.v3+json,             application/vnd.vegalite.v4+json, application/x-nteract-model-debug+json, text/vnd.plotly.v1+html | [jupyter-renderer extension](https://github.com/microsoft/vscode-notebook-renderers/blob/948c35d702c59f3952edc261f1d8449b98bcbb21/src/client/index.tsx#L35) | Uses [nteract](https://github.com/nteract/nteract/tree/main/packages) to render a whole bunch of other mime types. Also provides special handling of images so we can provide a plot viewer and other features |

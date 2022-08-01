This page describes what happens when we execute a cell in a notebook (or interactive window).

### Sequence Diagram
![image](https://user-images.githubusercontent.com/19672699/182199339-dc8d224d-9831-42da-8c68-6af5e10e4bdd.png)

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

### What happens in IPython

### How does IPython take over 'print'

### Execution result translation

### How renderers fit in


This page describes what happens when we execute a cell in a notebook (or interactive window).

### Sequence Diagram

<!-- Generated at sequencediagram.org

title Kernel Execution

participantgroup #lightgray Extension Host
participant VS Code
participant VSCodeNotebookController
participant KernelConnector
participant Kernel
participant KernelExecution
participant CellExecutionQueue
participant CellExecution
end
participantgroup #yellow IPython Kernel
participant IPython
end
VS Code->VSCodeNotebookController:handleExecute
VSCodeNotebookController->VS Code:create NotebookCellExecution
VSCodeNotebookController->KernelConnector:connect
KernelConnector->*Kernel:create
Kernel->*KernelExecution:create
VSCodeNotebookController->KernelExecution:executeCell
KernelExecution->*CellExecutionQueue:getOrCreate
KernelExecution->CellExecutionQueue:queue execution
CellExecutionQueue->CellExecutionQueue:run items in queue
CellExecutionQueue->CellExecution:executeCell
CellExecution->VS Code:get NotebookCellExecution

-->
### Controller and NotebookExecution

### What happens in IPython

### How does IPython take over 'print'

### Execution result translation

### How renderers fit in


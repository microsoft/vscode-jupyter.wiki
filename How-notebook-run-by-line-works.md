Notebook Run by line is very close to [debugging a cell](https://github.com/microsoft/vscode-jupyter/wiki/How-notebook-debug-cell-works). The differences in the sequence diagram are highlighted below:

![image](https://user-images.githubusercontent.com/19672699/180845309-8712b8e3-93bb-431c-a3e1-1878e6a448d8.png)


<!-- 

Generated at https://sequencediagram.org/ with this code:

title Notebook Cell Debugging

participant VS Code
participant DebuggingManager
participant Debugger
participant KernelDebugAdapter
participant RunByLineController#pink
participant IPython
VS Code->DebuggingManager:Debug cell clicked
DebuggingManager->*Debugger:creates with an attach
Debugger->VS Code:create attach debug session
VS Code->DebuggingManager:create debug adapter
DebuggingManager->*KernelDebugAdapter:creates
DebuggingManager->*RunByLineController:creates
DebuggingManager->VS Code:returns debug adapter
VS Code->KernelDebugAdapter:handleMessage - Initialize
KernelDebugAdapter->KernelDebugAdapter:Translate file paths
KernelDebugAdapter->IPython:requestDebug - Initialize
IPython->KernelDebugAdapter:requestDebug - Initialize response
KernelDebugAdapter<-#pink>RunByLineController:willSendEvent?
KernelDebugAdapter->VS Code:onDidSendMessage - Initialize response
VS Code->KernelDebugAdapter:handleMessage - ConfigurationDone
KernelDebugAdapter->KernelDebugAdapter:Translate file paths
KernelDebugAdapter->IPython:requestDebug - ConfigurationDone
IPython->KernelDebugAdapter:requestDebug - ConfiguratioDone response
KernelDebugAdapter<-#pink>RunByLineController:willSendEvent
RunByLineController->IPython:execute cell
KernelDebugAdapter->VS Code:onDidSendMessage - ConfigurationDone response
note over VS Code,IPython:normal debugging is established
IPython->KernelDebugAdapter:onIOPubMessage - stopped event
KernelDebugAdapter<-#pink>RunByLineController:willSendEvent?
RunByLineController-#pink>KernelDebugAdapter:debug step
KernelDebugAdapter-#pink>VS Code:custom request "step in"
VS Code-#pink>KernelDebugAdapter:handleMessage "step in"
KernelDebugAdapter-#pink>IPython:requestDebug "step in"

-->

Differences are described below.

### Different controller

Instead of a `DebugCellController`, a `RunByLineController` is created. This class intercepts messages from the debugger differently than the `DebugCellController` does. This intercepting is done in the willSendEvent override.

### Overriding what happens on a stop event

In a _run by line_ situation, the IP indicator is only supposed to step over lines in the cell. Internally this is done by doing a step into over and over. If the step into falls into another cell (or another module), the `RunByLineController` issues another step to continue until the IP indicator lands in the cell again.

That is happening in this sequence of events above:
- willSendEvent for stopped event
- willSendEvent says true, so `KernelDebugAdapter` does not send the stopped event to VS code
- willSendEvent issues a 'stepin' request to the adapter
- `KernelDebugAdapter` issues a 'customRequest' to the debugger
- `VS Code` turns that custom request into a message
- `KernelDebugAdapter` sends the request to debugpy inside the kernel
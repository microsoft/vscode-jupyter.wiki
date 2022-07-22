Notebook cell debugging is similar to how [python](https://github.com/microsoft/vscode-jupyter/wiki/How-python-debugging-works) debugging works. However it uses a DebugAdapter instead of just a DebugAdapterDescriptor.

There's a number of classes involved. This sequence diagram describes how they interact:

![image](https://user-images.githubusercontent.com/19672699/180579411-59e57613-26f0-4ca0-8367-b9802fa00482.png)

<!--

Sequence diagram generated from here:https://sequencediagram.org/

Using this input text:

title Notebook Cell Debugging

participant VS Code
participant DebuggingManager
participant Debugger
participant KernelDebugAdapter
participant DebugCellController
participant IPython
VS Code->DebuggingManager:Debug cell clicked
DebuggingManager->*Debugger:creates with an attach
Debugger->VS Code:create attach debug session
VS Code->DebuggingManager:create debug adapter
DebuggingManager->*KernelDebugAdapter:creates
DebuggingManager->*DebugCellController:creates
DebuggingManager->VS Code:returns debug adapter
VS Code->KernelDebugAdapter:handleMessage - Initialize
KernelDebugAdapter->KernelDebugAdapter:Translate file paths
KernelDebugAdapter->IPython:requestDebug - Initialize
IPython->KernelDebugAdapter:onIOPubMessage - Initialize response
KernelDebugAdapter<->DebugCellController:willSendEvent?
KernelDebugAdapter->VS Code:onDidSendMessage - Initialize response
VS Code->KernelDebugAdapter:handleMessage - setBreakpoints
KernelDebugAdapter->KernelDebugAdapter:Translate file paths
KernelDebugAdapter->IPython:requestDebug - setBreakpoints
IPython->KernelDebugAdapter:onIOPubMessage - setBreakpoints response
KernelDebugAdapter<->DebugCellController:willSendEvent?

KernelDebugAdapter->VS Code:onDidSendMessage - setBreakpoints response

-->

These different steps are described in detail below:

### Debug cell clicked
### Create of Debugger with an attach
### Launch attach debug session
### Creation of KernelDebugAdapter
### Creation of DebugCellController
### return DebugAdapter
### handleMessage Initialize
### Translate file paths
### requestDebug - Initialize
### onIOPubMessage - Initialize response
### willSendEvent?
### onDidSendMessage - Initialize response


Notebook cell debugging is similar to [python](https://github.com/microsoft/vscode-jupyter/wiki/How-python-debugging-works) debugging works only it does an attach to the kernel using IPython 7's built in debugpy support.

There's a number of classes involved. This sequence diagram describes how they interact:

![image](https://user-images.githubusercontent.com/19672699/180578890-67b78390-4fd6-4483-aad1-1a2ec2aba8ca.png)

<!--

Sequence diagram generated from here:https://sequencediagram.org/

Using this input text:

title Notebook Cell Debugging

participant VS Code
participant DebuggingManager
participant Debugger
participant KernelDebugAdapter
participant DebugCellController
participant DebugAdapterInlineImplementation
participant IPython
VS Code->DebuggingManager:Debug cell clicked
DebuggingManager->*Debugger:creates with an attach
Debugger->VS Code:create attach debug session
VS Code->DebuggingManager:create debug adapter
DebuggingManager->*KernelDebugAdapter:creates
DebuggingManager->*DebugCellController:creates
DebuggingManager->*DebugAdapterInlineImplementation:creates (with KernelDebugAdapter and DebugCellController)
DebugAdapterInlineImplementation->VS Code:debug adapter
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
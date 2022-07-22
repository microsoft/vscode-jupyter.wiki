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

The first step is the user clicking the 'Debug cell' button.  

The command handler then generates a launch.json entry that looks something like so:

```json

        {
            type: "Python Kernel Debug Adapter",
            name: "mynotebook.ipynb"
            request: 'attach',
            justMyCode: true,
            __mode: "debugCell",
            __cellIndex: 2
        };
```

where
- the type relates to a registered [DebugAdapterDescriptorFactory](https://code.visualstudio.com/api/references/vscode-api#DebugAdapterDescriptorFactory) that generates [DebugAdapterInlineImplementation](https://code.visualstudio.com/api/references/vscode-api#DebugAdapterInlineImplementation) objects. 
- it attaches to the kernel
- it has extra properties indicating which cell and whether or not it's debug cell or run by line. 

### Create of Debugger with an attach

The debugging manager then creates a [DebuggingManager](https://github.com/microsoft/vscode-jupyter/blob/dc9f22ea162903f8fbcc4977f1bd4f6aad5b4e35/src/platform/debugger/debugger.ts#L17) with this configuration. 

### Launch attach debug session

The `DebuggingManager` just starts debugging with the configuration. This switches VS code into debug mode.

### Creation of KernelDebugAdapter

Because a `DebugAdapterDescriptorFactory` was registered and its type was passed in the launch config, VS code will then attempt to create a DebugAdapterDescriptor. 

The [KernelDebugAdapter](https://github.com/microsoft/vscode-jupyter/blob/c68a25624fb3f46656795ef8a4d66a2db8e368ca/src/notebooks/debugger/kernelDebugAdapterBase.ts) is created as a result of this call and passed as the implementation to the [DebugAdapterInlineImplementation] https://code.visualstudio.com/api/references/vscode-api#DebugAdapterInlineImplementation

The `KernelDebugAdapter` is an in memory server that is supposed to listen to [DAP](https://microsoft.github.io/debug-adapter-protocol/) messages. For more information on handling `DAP` messages, see the description of [Python](https://github.com/microsoft/vscode-jupyter/wiki/How-python-debugging-works) debugging.

### Creation of DebugCellController

The `KernelDebugAdapter` is shared between cell debugging and run by line, the only difference being the `controller`. The `controllers` job is to intercept certain messages from VS code (and certain responses from debugpy) to force the behavior necessary for the mode it is in. For the `DebugCellController`, this means behaving just like ordinary python debugging.

### return DebugAdapter

After the `KernelDebugAdapter` and `DebugCellController` are created, the `DebugAdapterInlineImplementation` is returned to VS code. It will now use it to send all `DAP` messages to control the debug session.
### handleMessage Initialize

The first `DAP` message is [Initialize](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_Initialize).

The `KernelDebugAdapter`'s handleMessage is called with the contents of the `Initialize` message.

### Translate file paths

The `KernelDebugAdapter` then parses the contents of the message and translates the cell URI's in it to the expected `file name` paths debugpy will be seeing in `IPython`.

How does it know the file paths? `IPython` has a new special message - [dumpCell](https://jupyter-client.readthedocs.io/en/stable/messaging.html#additions-to-the-dap). This takes the contents of a cell and generates a temporary file for it. That temporary file is used as the translated file path.

### requestDebug - Initialize

The `Initialize` message is then sent to `IPython` by making the jupyter `[requestDebug](https://jupyter-client.readthedocs.io/en/latest/messaging.html#debug-request)` call.

Now you might wonder did `IPython` implement its own debugger? 

No, it actually loads `debugpy` into itself and forwards `DAP` requests to `debugpy`.

### onIOPubMessage - Initialize response

[Events](https://jupyter-client.readthedocs.io/en/latest/messaging.html#debug-event) from `debugpy` come back on the IO pub channel.

### willSendEvent?
### onDidSendMessage - Initialize response


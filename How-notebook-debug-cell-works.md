Notebook cell debugging is similar to how [python](https://github.com/microsoft/vscode-jupyter/wiki/How-python-debugging-works) debugging works. However it uses a DebugAdapter instead of a DebugAdapterDescriptor.

There's a number of classes involved. This sequence diagram describes how they interact:

![image](https://user-images.githubusercontent.com/19672699/180843965-692c4b40-716a-4ba0-8767-907f497c40fd.png)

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
IPython->KernelDebugAdapter:requestDebug - Initialize response
KernelDebugAdapter<->DebugCellController:willSendEvent?
KernelDebugAdapter->VS Code:onDidSendMessage - Initialize response
VS Code->KernelDebugAdapter:handleMessage - ConfigurationDone
KernelDebugAdapter->KernelDebugAdapter:Translate file paths
KernelDebugAdapter->IPython:requestDebug - ConfigurationDone
IPython->KernelDebugAdapter:requestDebug - ConfiguratioDone response
KernelDebugAdapter<->DebugCellController:willSendEvent
DebugCellController->IPython:execute cell
KernelDebugAdapter->VS Code:onDidSendMessage - ConfigurationDone response
note over VS Code,IPython:normal debugging is established
IPython->KernelDebugAdapter:onIOPubMessage - stopped event
KernelDebugAdapter<->DebugCellController:willSendEvent?
KernelDebugAdapter->VS Code:onDidSendMessage - stopped
-->

These different steps are described in detail below:

### Debug cell clicked

The first step is the user clicking the 'Debug cell' button.  

The command handler then generates a [launch configuration](https://code.visualstudio.com/Docs/editor/debugging#_launch-configurations) entry that looks something like so (it's not literally json, but rather a struct in memory):

```json
        {
            "type": "Python Kernel Debug Adapter",
            "name": "mynotebook.ipynb",
            "request": "attach",
            "justMyCode": true,
            "__mode": "debugCell",
            "__cellIndex": 2
        }
```

where
- the "type" relates to a registered [DebugAdapterDescriptorFactory](https://code.visualstudio.com/api/references/vscode-api#DebugAdapterDescriptorFactory) that generates [DebugAdapterInlineImplementation](https://code.visualstudio.com/api/references/vscode-api#DebugAdapterInlineImplementation) objects. 
- the "request" is an attach
- it has extra properties indicating which cell and whether or not it's debug cell or run by line. 

### Create of Debugger with an attach

The debugging manager then creates a [Debugger](https://github.com/microsoft/vscode-jupyter/blob/dc9f22ea162903f8fbcc4977f1bd4f6aad5b4e35/src/platform/debugger/debugger.ts#L17) with this configuration. 

### Launch attach debug session

The `DebuggingManager` just starts debugging with the configuration. This switches VS code into debug mode.

### Creation of KernelDebugAdapter

Because a `DebugAdapterDescriptorFactory` was registered and its type was passed in the launch config, VS code will then attempt to create a DebugAdapterDescriptor. 

The [KernelDebugAdapter](https://github.com/microsoft/vscode-jupyter/blob/c68a25624fb3f46656795ef8a4d66a2db8e368ca/src/notebooks/debugger/kernelDebugAdapterBase.ts) is created as a result of this call and passed as the implementation to the [DebugAdapterInlineImplementation](https://code.visualstudio.com/api/references/vscode-api#DebugAdapterInlineImplementation)

The `KernelDebugAdapter` is an in memory server that is supposed to listen to [DAP](https://microsoft.github.io/debug-adapter-protocol/) messages. For more information on handling `DAP` messages, see the description of [Python](https://github.com/microsoft/vscode-jupyter/wiki/How-python-debugging-works) debugging.

### Creation of DebugCellController

The `KernelDebugAdapter` is shared between cell debugging and run by line, the only difference being the `controller`. The `controllers` job is to intercept certain messages from VS code (and certain responses from debugpy) to force the behavior necessary for the mode it is in. For the `DebugCellController`, this means behaving just like ordinary python debugging.

### return DebugAdapter

After the `KernelDebugAdapter` and `DebugCellController` are created, the `DebugAdapterInlineImplementation` is returned to VS code. It will now use it to send all `DAP` messages to control the debug session.
### handleMessage Initialize

The first `DAP` message is [Initialize](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_Initialize).

The `KernelDebugAdapter`'s handleMessage is called with the contents of the `Initialize` message.

### Translate file paths

The `KernelDebugAdapter` then parses the contents of the message and translates the cell URI's in it to the expected `file name` paths debugpy will be seeing in `IPython`. This has to happen on every request (well because each request has the cell URI and not the paths the debugger expects)

How does it know the file paths? `IPython` has a new special message - [dumpCell](https://jupyter-client.readthedocs.io/en/stable/messaging.html#additions-to-the-dap). This takes the contents of a cell and generates a temporary file for it. That temporary file is used as the translated file path.

#### Why do we need dumpCell? 

Why not just translate the paths in the message to the <ipython-hash.py> format? This has a couple of advantages:

- Stepping into other cells from the point of the view of the debugger is just another file.
- dumpCell is on the remote machine so file paths are always local to the kernel
- ipykernel didn't need a [custom message](https://github.com/microsoft/vscode-jupyter/wiki/How-interactive-debugging-works-(old-way)#remapping-file-names) so that debugpy knew how to map files

### requestDebug - Initialize

The `Initialize` message is then sent to `IPython` by making the jupyter [requestDebug](https://jupyter-client.readthedocs.io/en/latest/messaging.html#debug-request) call.

Now you might wonder did `IPython` implement its own debugger? 

No, it actually loads `debugpy` into itself and forwards `DAP` requests to `debugpy`.

### requestDebug - Initialize response

Since the `requestDebug` is just a normal jupyter message, the response is handled just like an execute. 

### willSendEvent?

At this point the `KernelDebugAdapter` has the response from `IPython`. It then gives the `DebugCellController` the chance to swallow the message (or send a different response). For `Initialize` the message is ignored.

### onDidSendMessage - Initialize response

The `KernelDebugAdapter` then fires an event for VS code to handle that contains the response.

This same pattern is used to handle requests and responses until debugging is setup.

### ConfigurationDone message exception

Except for the [ConfigurationDone](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_ConfigurationDone) message. When this message comes back from the debugger, it means debugging is established. VS code is now 'attached' to the kernel.

This is when the `DebugCellController` intercepts the message and tells the kernel to start executing a cell.

### onIOPubMessage: stopped event

At some point `debugpy` will need to send an event to VS code to indicate the process has stopped. Since there's no 'event' mechanism in the JMP, an out of bound [message](https://jupyter-client.readthedocs.io/en/latest/messaging.html#debug-event) is delivered on the IO Pub channel.

### willSendEvent?

Just like with the responses to `DAP` messages, the `DebugCellController` is given the chance to swallow or change the stopped event. This is where the `RunByLineController` (if it was used here) would make a different choice and alter the behavior of the stopped event.

### onDidSendMessage - stopped

The stopped event is forwarded onto VS code, indicating that the debugger should stop. After this event is received in VS code, just like with [Python](https://github.com/microsoft/vscode-jupyter/wiki/How-python-debugging-works#what-happens-when-a-breakpoint-hits), VS code will then ask the `KernelDebugAdapter` for variables, stack frames, threads, and modules.


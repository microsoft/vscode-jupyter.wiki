This page talks about how the python extension debugs a local python script from the point of view of an extension developer. It's being discussed here because it's really the basis for the [rest of debugging](https://github.com/microsoft/vscode-jupyter/wiki/How-debuggers-work) in the Jupyter extension.

If you want to know how to **use** the python debugger, go [here](https://code.visualstudio.com/docs/python/debugging)

### Pieces involved

![image](https://user-images.githubusercontent.com/19672699/180329737-3b93db23-4e80-4088-bb1b-e711d44d0ec0.png)

(Borrowed from https://code.visualstudio.com/api/extension-guides/debugger-extension)

In order to hook into that workflow, the Python extension calls `registerDebugAdapterDescriptorFactory` with a type of `python`. (See [here](https://code.visualstudio.com/api/references/vscode-api) for a description of the registerDebugAdapterDescriptorFactory API)

This sets up VS code to call the Python extension whenever a debug launch of type `python` occurs.

This would look like so in a launch.json:

```json
    {
      "name": "Python: Current File",
      "type": "python", // Notice 'python' here. It corresponds to the registered factory
      "request": "launch",
      "program": "${file}",
      "console": "integratedTerminal"
    },
```

ONn launch, VS code will use the launch.json entry descriptors and call into the `DebugAdapterDescriptorFactory::createDebugAdapterDescriptor` for the registered type.

The python extension would then return a structure describing an executable to run. That executable is a 'debug' server that is expected to communicate with VS code over stdio. That server handles 'debugging' the python file.

The structure describing the server would look something like so:

```json
{
   executable: "c:\\users\\rich\\miniconda\\envs\\myenv\\scripts\\python.exe"
   args: [
      "'c:\\Users\\rich\\.vscode\\extensions\\ms-python.python-2022.10.1\\pythonFiles\\lib\\python\\debugpy\\launcher'",
      "57624",
      "--",
      "foo.py"
   ]
}
```
  
The 'debugpy' launcher creates a server that will sit and listen on stdin for messages.

### DAP

What sort of messages does it listen to? 

It uses the [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/) (or DAP for short).

The DAP has messages for stuff like:

- [Launching a new process](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_Launch)
- [Setting breakpoints](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_SetBreakpoints)
- Querying for [variables](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_Variables), [stack frames](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_StackTrace), and [threads](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_Threads)
- Send [step into](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_StepIn)/step out/step over commands
- Responding with [break states from breakpoints or stepping or exceptions](https://microsoft.github.io/debug-adapter-protocol/specification#Events_Stopped)

### Messages on startup

### What happens when a breakpoint hits

### Looking at messages yourself
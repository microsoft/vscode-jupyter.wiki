This page talks about how the python extension debugs a local python script from the point of view of an extension developer. It's being discussed here because it's really the basis for the [rest of debugging](https://github.com/microsoft/vscode-jupyter/wiki/How-debuggers-work) in the Jupyter extension.

If you want to know how to **use** the python debugger, go [here](https://code.visualstudio.com/docs/python/debugging)

### How does VS code allow for custom debuggers?

![image](https://user-images.githubusercontent.com/19672699/180329737-3b93db23-4e80-4088-bb1b-e711d44d0ec0.png)

(Borrowed from https://code.visualstudio.com/api/extension-guides/debugger-extension)

In order to hook into that workflow, the Python extension calls `registerDebugAdapterDescriptorFactory` with a type of `python`. (See [here](https://code.visualstudio.com/api/references/vscode-api) for a description of the registerDebugAdapterDescriptorFactory API)

This tells VS code to call the Python extension whenever a debug launch of type `python` occurs.

#### Launch.json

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

On launch, VS code will use the launch.json entry descriptors and call into the `DebugAdapterDescriptorFactory::createDebugAdapterDescriptor` for the registered type.

The python extension would then return a structure describing an executable to run. That executable is a 'debug' server that is expected to communicate with VS code over stdio. That server handles 'debugging' the python file.

The structure describing the server would look something like so:

```json
{
   "executable": "c:\\users\\rich\\miniconda\\envs\\myenv\\scripts\\python.exe"
   "args": [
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

VS code sends DAP messages to the debugger to prepare it for debugging. They generally follow this order:

- [Initialize](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_Initialize) - First message always. Indicates capabilities supported by the client and the server responds with which capabilities it allows. This might be something like whether or not it supports fetching variable values.
- [Launch](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_Launch) - Second message when launching. Contains the data in the launch.json. In debugpy's case, this would be python interpreter to use, the script to debug, arguments, environment, and a bunch of other flags. 
- [Set Breakpoints](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_SetBreakpoints) - Breakpoints are sent prior to a 'configurationDone' message so that the process has all of its breakpoints before the debugging actually starts
- [Configuration Done](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_ConfigurationDone) - VS code sends this if the debugger supports it, but basically it means no more messages, go ahead and start debugging.

### What happens when a breakpoint hits

Debugging a process isn't really useful unless you can actually 'stop' at some point in the process and inspect state. This is handled by the server sending a [stopped](https://microsoft.github.io/debug-adapter-protocol/specification#Events_Stopped) event. The stopped event indicates why it stopped (you stepped, you hit a breakpoint).

VS code then needs to fill out its variable windows, so it sends a bunch of requests:
- [Threads](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_Threads) to get the list of threads
- [Stack Trace](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_StackTrace) for the active thread to get the list of frames
- [Scopes](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_Scopes) to get scopes for variables (this would be like current function, global, etc). Scope values contain a reference to retrieve variables for a scope.
- [Variables](https://microsoft.github.io/debug-adapter-protocol/specification#Requests_Variables) to get the list of variables for the currently showing scope.

You can see in VS code what the result of those different requests look like:

![image](https://user-images.githubusercontent.com/19672699/180487664-4c37856b-3cda-446e-9da2-e0a5b0f9783e.png)

In this image there were multiple scopes for the current stack frame.

### Looking at messages yourself

Debugpy supports logging all of the DAP messages by setting a few environment variables:
- PYDEVD_DEBUG=1 
- DEBUGPY_LOG_DIR=<existing dir>
- PYDEVD_DEBUG_FILE=<existing dir>

There's a batch script to set these before starting VS code [here](https://github.com/microsoft/vscode-jupyter/blob/6e62922e8942fc24f79d7beb666eb69aa9432499/debugpy_logging.cmd#L1-L3).

This generates logs with data like so:

```json
D+00000.094: Client[1] --> {
                 "seq": 1,
                 "type": "request",
                 "command": "initialize",
                 "arguments": {
                     "clientID": "vscode",
                     "clientName": "Visual Studio Code",
                     "adapterID": "python",
                     "pathFormat": "path",
                     "linesStartAt1": true,
                     "columnsStartAt1": true,
                     "supportsVariableType": true,
                     "supportsVariablePaging": true,
                     "supportsRunInTerminalRequest": true,
                     "locale": "en-us",
                     "supportsProgressReporting": true,
                     "supportsInvalidatedEvent": true,
                     "supportsMemoryReferences": true
                 }
             }

D+00000.094: /handling #1 request "initialize" from Client[1]/
             Capabilities: {
                 "supportsVariableType": true,
                 "supportsVariablePaging": true,
                 "supportsRunInTerminalRequest": true,
                 "supportsMemoryReferences": true
             }

D+00000.094: /handling #1 request "initialize" from Client[1]/
             Expectations: {
                 "locale": "en-us",
                 "linesStartAt1": true,
                 "columnsStartAt1": true,
                 "pathFormat": "path"
             }

D+00000.094: /handling #1 request "initialize" from Client[1]/
             Client[1] <-- {
                 "seq": 3,
                 "type": "response",
                 "request_seq": 1,
                 "success": true,
                 "command": "initialize",
                 "body": {
                     "supportsCompletionsRequest": true,
                     "supportsConditionalBreakpoints": true,
                     "supportsConfigurationDoneRequest": true,
                     "supportsDebuggerProperties": true,
                     "supportsDelayedStackTraceLoading": true,
                     "supportsEvaluateForHovers": true,
                     "supportsExceptionInfoRequest": true,
                     "supportsExceptionOptions": true,
                     "supportsFunctionBreakpoints": true,
                     "supportsHitConditionalBreakpoints": true,
                     "supportsLogPoints": true,
                     "supportsModulesRequest": true,
                     "supportsSetExpression": true,
                     "supportsSetVariable": true,
                     "supportsValueFormattingOptions": true,
                     "supportsTerminateDebuggee": true,
                     "supportsGotoTargetsRequest": true,
                     "supportsClipboardContext": true,
                     "exceptionBreakpointFilters": [
                         {
                             "filter": "raised",
                             "label": "Raised Exceptions",
                             "default": false,
                             "description": "Break whenever any exception is raised."
                         },
                         {
                             "filter": "uncaught",
                             "label": "Uncaught Exceptions",
                             "default": true,
                             "description": "Break when the process is exiting due to unhandled exception."
                         },
                         {
                             "filter": "userUnhandled",
                             "label": "User Uncaught Exceptions",
                             "default": false,
                             "description": "Break when exception escapes into library code."
                         }
                     ],
                     "supportsStepInTargetsRequest": true
                 }
             }
```

This is the debugpy.adapter log and shows the DAP messages and their responses.
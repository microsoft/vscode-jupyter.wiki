The [Interactive Window](https://code.visualstudio.com/docs/python/jupyter-support-py) is used for running cells in a python script. One of the capabilities of running these cells is to debug them.

This page will describe how this debugging is implemented under the covers.

### What does debug cell do?

![image](https://user-images.githubusercontent.com/19672699/180567130-aa39b772-c162-475a-8cfe-2947ba0bbfa7.png)

<!--
 Generated at https://sequencediagram.org/ with the following text:
title Interactive Window Debugging

participant VS Code#lightgreen
participant Jupyter#lightblue
participant Kernel#lightyellow
VS Code->Jupyter:Debug cell clicked
Jupyter->Kernel:Start debugpy listening
Jupyter->VS Code:Debug attach
Jupyter->Kernel:Replace kernel's run cell handler
Jupyter->Kernel:Remap source files
Jupyter->Kernel:Enable thread tracing
Jupyter->Jupyter:Add breakpoint to source
Jupyter->Kernel:Execute cell with new source
Kernel->VS Code:Stop Event
 -->

This sequence diagram is explained below:

### Inject debugpy

The first step is to inject debugpy into kernel. Without knowing what the process id of the kernel is, we need a way to have the kernel ready for attach. We do this by running this code in the kernel:

```python
import debugpy
debugpy.listen(('localhost', 0))
```

That causes debugpy to start a server and returns the port to listen on. We use this port to generate a launch config. Something that looks like so:

```json
        {
            "type": "python",
            "request": "attach",
            "connect": { "host": "localhost", "port": 5678 },
            "justMyCode": true
        },

```

This 

## Attaching

The launch config generated in the previous step is used to attach the debugger to the running debugpy server (much like done [here](https://github.com/microsoft/vscode-jupyter/wiki/How-python-debugging-works#launchjson) for launching debugging of a python file).

VS code then transitions to debug mode. It just sits there waiting for an event from the debuggee.

### Translation of file paths
### Changing cell hashes
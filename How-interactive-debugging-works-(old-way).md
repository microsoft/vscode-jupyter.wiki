The [Interactive Window](https://code.visualstudio.com/docs/python/jupyter-support-py) is used for running cells in a python script. One of the capabilities of running these cells is to debug them.

This page will describe how this debugging is implemented under the covers.

### What does debug cell do?

![image](https://user-images.githubusercontent.com/19672699/180502340-fe59ae64-d349-4514-a3e2-29a29733cd74.png)

<!--
 Generated at https://sequencediagram.org/ with the following text:
title Interactive Window Debugging

participant VS Code#lightgreen
participant Jupyter#lightblue
participant Kernel#lightyellow
VS Code->Jupyter:Debug cell clicked
Jupyter->VS Code:Debug attach
Jupyter->Kernel:Replace kernel's run cell handler
Jupyter->Kernel:Remap source files
Jupyter->Kernel:Enable thread tracing
Jupyter->Jupyter:Add breakpoint to source
Jupyter->Kernel:Execute cell with new source
Kernel->VS Code:Stop Event
 -->

This sequence diagram is explained below:

### Special case to get 'debugpy' attached
### Translation of file paths
### Changing cell hashes
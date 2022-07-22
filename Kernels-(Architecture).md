**Pre-requisites**
* Please read [Terminology](https://github.com/microsoft/vscode-jupyter/wiki/Terminology)

## Overview

The core functionalities offered by the Kernels component are

* Kernel discovery and launching. More details in [general overview](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)) and [code architecture](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Discovery-(architecture))
  * Discovery. Responsible for finding Jupyter [kernel specs](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#kernel-specs) on user's machine, connecting to [remote jupyter servers](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#3-remote-kernel-specs) and [turning Python Environments](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#4-listing-python-environments-as-kernels) into Jupyter specs. 
  * Kernel launcher. [Launching](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#launchingstarting-kernels) the selected Jupyter kernel with proper environment.
* Execution. Handling the messages between the extension and Jupyter kernel.

Below graphs is a bird view of where kernels are from, how they are launched and what's being exposed once kernels are launched and connected:

* The kernel component can list all kernels found from multiple sources. The source of kernels limits how a kernel can be launched.
  * Globally installed kernel specs are started as separate processes by default and the extension will connect to it through `zeromq`.
    * If `zeromq` is not available, then we would attempt to launch `jupyter notebook|lab` and connect to the kernels through Jupyter Server API.
  * Jupyter servers created outside of the extension can be connected and communicated through Jupyter Server API.
  * Lastly, Python environments can be used as "kernel" (see [details](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#4-listing-python-environments-as-kernels))

<img width="1154" alt="image" src="https://user-images.githubusercontent.com/876920/180491237-eda049dc-70de-4fe6-8e22-0aef6761e9a1.png">


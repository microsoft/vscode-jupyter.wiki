**Pre-requisites**
* Please read [Terminology](https://github.com/microsoft/vscode-jupyter/wiki/Terminology)

## Overview

The core functionalities offered by the Kernels component are

* Kernel discovery and launching. More details in [general overview](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)) and [code architecture](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Discovery-(architecture))
  * Discovery. Responsible for finding Jupyter [kernel specs](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#kernel-specs) on user's machine, connecting to [remote jupyter servers](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#3-remote-kernel-specs) and [turning Python Environments](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#4-listing-python-environments-as-kernels) into Jupyter specs. 
  * Kernel launcher. [Launching](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#launchingstarting-kernels) the selected Jupyter kernel with proper environment.
* Execution. [Handling the messages](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Execution) between the extension and Jupyter kernel.
* Raw vs Jupyter kernels. There are [two types](https://github.com/microsoft/vscode-jupyter/wiki/Raw-vs-Jupyter-Kernels) of connections we create.

## How does it work end to end

Below graphs is a bird view of where kernels are loaded from, how they are launched and what's being exposed once kernels are launched and connected:

* The kernel component can list all kernels found from multiple sources. The source of kernels limits how a kernel can be launched.
  * Globally installed kernel specs are started as separate processes by default and the extension will connect to it through `zeromq`.
    * If `zeromq` is not available/enabled, then we would attempt to launch `jupyter notebook|lab` and connect to the kernels through Jupyter Server API.
  * Jupyter servers created outside of the extension can be connected and communicated through Jupyter Server API.
  * Lastly, Python environments can be used as "kernel" (see [details](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#4-listing-python-environments-as-kernels)), we would install `ipykernel` to the Python environment and start the kernel process.
    * There might be Jupyter kernel specs installed in Python environments, they can be started like the globally installed kernel specs
    * Before starting kernels from Python environments, we need to activate the environment first to ensure the kernel process have all the required environment variables loaded
* Once the kernels are started, we can communicate with the kernels through the same library and protocol ([Jupyter Messaging Protocol](https://jupyter-protocol.readthedocs.io/en/latest/messaging.html)). The message handling component is also exposed publicly to allow features to be built on top, including
  * Update notebook cell outputs through `NotebookController`
  * Handle [IPyWidgets](https://github.com/microsoft/vscode-jupyter/wiki/Component:-IPyWidgets)
  * Handle [Debugging](https://github.com/microsoft/vscode-jupyter/wiki/How-debuggers-work)
  * Exposed to [3rd party extensions](https://github.com/microsoft/vscode-jupyter/wiki/Accessing-Jupyter-Kernels-from-3rd-party-extensions)


<img width="1213" alt="image" src="https://user-images.githubusercontent.com/876920/180497952-8c084830-60c3-44bd-b6f3-3e11f507a1e5.png">
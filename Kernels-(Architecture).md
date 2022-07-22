**Pre-requisites**
* Please read [Terminology](https://github.com/microsoft/vscode-jupyter/wiki/Terminology)

## Overview

The core functionalities offered by the Kernels component are

* Kernel discovery and launching. More details in [general overview](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)) and [code architecture](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Discovery-(architecture))
  * Discovery. Responsible for finding Jupyter [kernel specs](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#kernel-specs) on user's machine, connecting to [remote jupyter servers](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#3-remote-kernel-specs) and [turning Python Environments](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#4-listing-python-environments-as-kernels) into Jupyter specs. 
  * Kernel launcher. [Launching](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#launchingstarting-kernels) the selected Jupyter kernel with proper environment.
* Execution. Handling the messages between the extension and Jupyter kernel.


<img width="1154" alt="image" src="https://user-images.githubusercontent.com/876920/180491237-eda049dc-70de-4fe6-8e22-0aef6761e9a1.png">



## Pre-requisites
* Please read the Wiki page [Terminology](https://github.com/microsoft/vscode-jupyter/wiki/Terminology)
* Please read the Wiki page [General overview of Kernel Discovery & Execution in Jupyter](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)) for a general (non-technical) overview on:
  * How and where are kernels specifications are found/located
  * How are kernels (processes) launched


<img alt="Notebook Controller" src="https://user-images.githubusercontent.com/1948812/150443242-7e4d5bf6-16d1-421d-b842-0f24914549d1.png" height=250></img>

<details>
    <summary>Mermaid Diagrams</summary>

```mermaid
flowchart TB
    A[NotebookController] --> B & C;
    B["ILocalKernelFinder.listKernels()"];
    C{Remote jupyter\n connection setup?} --> G
    G["IRemoteKernelFinder.listKernels()"];
```

```mermaid
flowchart TB
    A["ILocalKernelFinder.listKernels()"] --> C;
    subgraph Local Kernels
    C["localKernelFinder.listKernels()"] --> E & F;
    E["LocalKnownPathKernelSpecFinder.listKernels() \n (list global non-python kernelspecs)"];
    F["LocalPythonAndRelatedNonPythonKernelSpecFinder.listKernels() \n (list kernelspecs inside Python environments & list Python interpreters as kernelspecs)"] --> G & H;
    G["LocalKnownPathKernelSpecFinder.listKernels() \n (list python kernelspecs)"];
    H["IInterpreterService \n Use this to fetch list of all interpreters, their details (such as paths to look for kernelspecs)"];
    end
```

```mermaid
flowchart TB
    A[NotebookController] --> B;
    subgraph Remote Kernels
    B["IRemoteKernelFinder.listKernels()"] --> C;
    C["remoteKernelFinder.listKernels()"] --> E & F & G & H;
    E["IJupyterSessionManagerFactory.create() \n (Create Jupyter Session for @jupyterlabs/services)"];
    F["IJupyterSessionManager.getKernelSpecs()"];
    G["IJupyterSessionManager.getRunningKernels()"];
    H["IJupyterSessionManager.getRunningSessions() \n (To get information about running kernels)"];
    end
```

</details>

## Local Kernel discovery:
* Local kernels are fetch in [localKernelFinder.ts](https://github.com/microsoft/vscode-jupyter/blob/main/src/client/datascience/kernel-launcher/localKernelFinder.ts)
* The above class fetches kernels using the two classes
1. [LocalKnownPathKernelSpecFinder](https://github.com/microsoft/vscode-jupyter/blob/main/src/client/datascience/kernel-launcher/localKnownPathKernelSpecFinder.ts)
		This is responsible for discovering non-python kernel specs in known paths on disc.
2. [LocalPythonAndRelatedNonPythonKernelSpecFinder](https://github.com/microsoft/vscode-jupyter/blob/main/src/client/datascience/kernel-launcher/localPythonAndRelatedNonPythonKernelSpecFinder.ts)
		This is responsible for discovering kernel specs in the python environments and returning kernel specs that can be used to start Python Environments as kernels.
		(again, please read pre-requisite section above)
		This uses [LocalKnownPathKernelSpecFinder](https://github.com/microsoft/vscode-jupyter/blob/main/src/client/datascience/kernel-launcher/localKnownPathKernelSpecFinder.ts) to fetch Python Kernel specs on disc.
		This uses `IInterpreterService` to get a list of all interpreters and find kernelspecs within the interpreter directory.
		Duplicate kernelspecs are removed here (e.g. if user installed Jupyter, then a kernelspec is registered, but we can just ignore most of them and just list a hand-crafted kernelspec for the Interpreter instead).

<img alt="Local Kernel discovery" src="https://user-images.githubusercontent.com/1948812/150443681-9d2a0a90-ca95-401c-ac91-e51e4e284b1b.png" height=250></img>

## Remote Kernel discovery:
* Local kernels are fetch in [remoteKernelFinder.ts](https://github.com/microsoft/vscode-jupyter/blob/main/src/client/datascience/kernel-launcher/remoteKernelFinder.ts)
* Create a `IJupyterSessionManager` using `IJupyterSessionManagerFactory.create` (for the remote connection currently configured).
* Get a list of kernel specs using `IJupyterSessionManager.getKernelSpecs()`
* Get a list of running kernels from `IJupyterSessionManager.getRunningKernels()`
* Get more information about the running kernels from `IJupyterSessionManager.getRunningSessions()`

<img alt="Remote Kernel discovery" src="https://user-images.githubusercontent.com/1948812/150443752-485fca11-2059-424e-92cf-0d4e3c8e3a26.png" height=250></img>


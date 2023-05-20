# Old Architecture

From >30 method calls down to 5
Its actually to complicated to draw the diagram.
* Step 1, start the server and get the connection information IConnection
this requires 
- starting the server & then connecting to the server
- or connecting to the remote server
* Step 2, after we have IConnection, now get the session ISession
Now connect to the server.
For this we need to ensure the server is started, and we repeat a lot of the code in step 1 (we hit caches and exit)

This re-execution of a lot of the code is what complicates it, sure we have a lot if `if... else` and the like to prevent re-execution, but having so many conditions complicates the code.

```mermaid
---
title: Start Kernel (Python Environment with ZMQ)
---
flowchart TD
    A[NotebookController.handleExecution] --> B
    B[KernelConnector.connectToKernel] -- IKernel --> C
    C[IKernel.executeCell] --> D[INotebookProvider.create]
    D -- IKernelConnectionSession --> E{Local With ZMQ?}
    E -- No --> F[IJupyterNotebookProvider.connect]    
    subgraph Connect
    F --> F1[IJupyterServerProvider.getOrCreateServer]
    F1 --> F1A{Is Remote}
    F1A -- Yes --> F11A[IJupyterServerUriStorage.addToUriList]
    F1 --> F2[IJupyterExecution.getServer]
    F2 --> F4[NotebookServerProvider.createServer]
    F4 --> F5[IJupyterExecution.getServer]
    F5 --> F6[IJupyterExecution.connectToNotebookServer]
    F6 --> F6A{Local or Remote}
    F6A -- Remote-Base_Class --> F6B[JupyterExecutionBase.connectToNotebookServer]
    F6B --> F6C[JupyterConnection.createConnectionInfo]
    F6C -- IJupyterConnection --> F6D[INotebookServerFactory.createNotebookServer argument IJupyterConnection]
    F6D --> F6F[sessionManagerFactory.create]
    F6F --> F6G[new HostJupyterServer]
    F6G --> F6H[HostJupyterServer.connection]
    F6H --> F6J[IJupyterConnection]
    end

    F6J --> Session[IJupyterNotebookProvider.createNotebook]
    Session --> Session1[IJupyterServerProvider.getOrCreateServer]
    Session1 --> Session2Remote{Is Remote}
    Session2Remote -- Local-Override_Sub_Class --> Session2Local[ServerCache.getOrCreate]
    Session2Local --> Session2Local1[INotebookStarter.start]
    Session2Local -- IJupyterConnection --> Session2Local2[INotebookServerFactory.createNotebookServer argument IJupyterConnection]

    Session2Remote -- Yes --> Session2RemoteAddToList[IJupyterServerUriStorage.addToUriList]
    Session2Remote --> Session2Remote1[IJupyterExecution.getServer]
    Session2Remote1 --> Session2Remote14[NotebookServerProvider.createServer]
    Session2Remote14 --> Session2Remote15[IJupyterExecution.getServer]
    Session2Remote15 --> Session2Remote16[IJupyterExecution.connectToNotebookServer]
    Session2Remote16 --> Session2Remote16A{Local or Remote}
    Session2Remote16A -- Remote-Base_Class --> Session2Remote16B[JupyterExecutionBase.connectToNotebookServer]
    Session2Remote16B --> Session2Remote16C[JupyterConnection.createConnectionInfo]
    Session2Remote16C -- IJupyterConnection --> Session2Remote16D[INotebookServerFactory.createNotebookServer argument IJupyterConnection]
    Session2Remote16D --> Session2Remote16F[sessionManagerFactory.create]
    Session2Remote16F --> Session2Remote16G[new HostJupyterServer]

    F6A -- Local-Override_Sub_Class --> F61B[ServerCache.getOrCreate]
    F61B --> F61C[INotebookStarter.start]
    F61C -- IJupyterConnection --> F6D[INotebookServerFactory.createNotebookServer argument IJupyterConnection]

    E -- Yes --> G[IRawNotebookProvider.createNotebook]
    G --> G1[new RawJupyterSession]
    subgraph RawJupyterSession
    G1 --> G2[RawJupyterSession.connect]
    G2 --> G3[IKernelLauncher.launch]
    G3 --> G4[IKernelProcess]
    end

```

# New Architecture


```mermaid
---
title: Start Kernel (Python Environment with ZMQ)
---
flowchart TD
    A[NotebookController.handleExecution] --> B
    B[KernelConnector.connectToKernel] -- IKernel --> C
    C[IKernel.executeCell] --> D[IKernelSessionFactory.create]
    D --> E{NoZMQ or ZMQ}
    E -- ZMQ --> ZMQ[IRawKernelSessionFactory.create]
    ZMQ --> G1[new RawJupyterSession]
    subgraph RawJupyterSession
    G1 --> G2[RawJupyterSession.connect]
    G2 --> G3[IKernelLauncher.launch]
    G3 --> G4[IKernelProcess]
    end

    E -- No_ZMQ --> NoZMQ[JupyterKernelSessionFactory.create]
    NoZMQ --> NoZMQ1{Local or Remote}
    NoZMQ1 -- Remote --> Remote2[JupyterConnection.createConnectionInfo]
    Remote2 -- IJupyterConnection --> Remote3[IJupyterSessionManagerFactory.create]
    Remote3 --> Remote4[IJupyterSessionManager.startNew]
    Remote4 --> IJupyterKernelSession
    NoZMQ1 -- Local --> Local[IJupyterServerProvider.getOrStartServer]
    Local --> Local1[IJupyterServerHelper.startServer]
    Local1 -- IJupyerConnection --> Remote3
```

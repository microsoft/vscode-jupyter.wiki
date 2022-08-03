This page describes how the Jupyter extension uses the [@jupyterlab/services](https://www.npmjs.com/package/@jupyterlab/services) npm module to connect and control Jupyter kernels.

# What is it and why do we need it?

Jupyter [kernels](https://docs.jupyter.org/en/latest/projects/kernels.html#kernels) are processes that handle a set of messages called the [Jupyter Messaging Protocol](https://jupyter-client.readthedocs.io/en/stable/messaging.html) (or JMP for short).

In this diagram below, those messages are sent over the [0MQ](https://zeromq.org/get-started/?language=python#) portion.

<img src="https://user-images.githubusercontent.com/19672699/182707869-fc7933c8-89d2-422c-b2e3-bff71df10a88.png" height=100/>

We (the Jupyter Extension) need to send these messages to and from a Jupyter kernel. 

The Jupyter org has provided the [@jupyterlab/services](https://www.npmjs.com/package/@jupyterlab/services) npm module to help us do just that. 

<img src="https://user-images.githubusercontent.com/19672699/182707317-f083f73b-4739-47ef-85d6-04ffd759ee6e.png" height=100/>


This npm module:

- Opens a [websocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) to the notebook server (see [raw zmq](#raw-zmq) for what we do when not using a Jupyter server)
- Creates an [IKernelConnection](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html) interface for talking to the kernel
- Translates calls on the [IKernelConnection](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html) to [message](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernelmessage.imessage.html) structures
- Serializes the [message](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernelmessage.imessage.html) structures into a specific [wire-protocol](https://jupyter-client.readthedocs.io/en/latest/messaging.html#the-wire-protocol) that all kernels must implement
- Sends the serialized message over the [websocket](https://jupyter-kernel-gateway.readthedocs.io/en/latest/websocket-mode.html#websocket-resources) to the [server](https://jupyter-notebook.readthedocs.io/en/stable/public_server.html). The server will multiplex the message to the correct [0MQ socket](https://zeromq.org/socket-api/).
- Deserializes result [messages](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernelmessage.imessage.html) from the [wire-protocol](https://jupyter-client.readthedocs.io/en/latest/messaging.html#the-wire-protocol) back into messages, which in turn get changed into [events](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html#iopubmessage) in javascript.

The npm module essentially handles all communication to and from a kernel so that javascript can treat the kernel like a local object. 

![image](https://user-images.githubusercontent.com/19672699/182709341-26a608e5-0cba-42e7-ba86-f596619d4981.png)


<!-- Diagram created at mermaid.live 

sequenceDiagram

    participant Jupyter Extension
    participant @JupyterLab/Services
    participant Notebook Server
    participant Kernel
    autonumber
    Jupyter Extension->>@JupyterLab/Services:create IKernelConnection
    @JupyterLab/Services->>Notebook Server:open websocket
    Jupyter Extension->>@JupyterLab/Services:IKernelConnection::requestExecute
    @JupyterLab/Services->>@JupyterLab/Services:create message
    @JupyterLab/Services->>@JupyterLab/Services:serialize message
    @JupyterLab/Services->>Notebook Server:send to websocket
    Notebook Server->>Kernel:send on correct channel
    Kernel->>Notebook Server:receive response
    Notebook Server->>@JupyterLab/Services:receive response
    @JupyterLab/Services->>@JupyterLab/Services:deserialize message
    @JupyterLab/Services->>Jupyter Extension:IKernelConnection:onIOPubMessage

-->

# Raw ZMQ 

We started with the [@jupyterlab/services](https://www.npmjs.com/package/@jupyterlab/services) because the first version of the Jupyter extension always talked to a [notebook server](https://jupyter-notebook.readthedocs.io/en/stable/public_server.html), either by us starting one or the user providing one.

There were frequent issues with that and we switched to a [more direct](https://github.com/microsoft/vscode-jupyter/wiki/Raw-vs-Jupyter-Kernels) approach.

The direct (or raw as it's called elsewhere) doesn't talk to a notebook server though. Instead it talks directly to the kernels over zmq:

<img src="https://user-images.githubusercontent.com/19672699/180885774-09674dd2-5dd8-449f-97f0-5258c999558f.png" height=300/>

This means we don't have a websocket to connect to. However, since we were using the [@jupyterlab/services](https://www.npmjs.com/package/@jupyterlab/services)::IKernelConnection as the standard way of communicating with kernels, we `tricked` jupyterlab services into thinking it was still talking to a server.

Essentially this part here:

![image](https://user-images.githubusercontent.com/19672699/182720804-ed7c2c50-6d4b-49d8-99b0-c74c3a1d2a10.png)

Raw changes the sequence diagram to look like so:

![image](https://user-images.githubusercontent.com/19672699/182722067-3e84f796-f39f-4998-9017-029af3590be3.png)

<!-- Raw version 

sequenceDiagram

    participant Jupyter Extension
    participant @JupyterLab/Services
    participant RawSocket
    participant Kernel
    autonumber
    Jupyter Extension->>@JupyterLab/Services:create IKernelConnection
    @JupyterLab/Services->>RawSocket:create websocket
    RawSocket->>Kernel:start process
    Jupyter Extension->>@JupyterLab/Services:IKernelConnection::requestExecute
    @JupyterLab/Services->>@JupyterLab/Services:create message
    @JupyterLab/Services->>@JupyterLab/Services:serialize message
    @JupyterLab/Services->>RawSocket:send to websocket
    RawSocket->>Kernel:send on correct channel
    Kernel->>RawSocket:receive response
    RawSocket->>@JupyterLab/Services:receive response
    @JupyterLab/Services->>@JupyterLab/Services:deserialize message
    @JupyterLab/Services->>Jupyter Extension:IKernelConnection:onIOPubMessage
-->

In the diagram, the `Notebook Server` has now been replaced by a `RawSocket`. The implementation for this can be found [here](https://github.com/microsoft/vscode-jupyter/blob/98d802e2c626a6767a38a552c41fa9e431cf8c3b/src/kernels/raw/session/rawSocket.node.ts#L37).

#### Note: Special services changes

Since the `RawSocket` is talking directly to the kernel, it needs to serialize/deserialize on its own. To facilitate this, we replace the serialization in the [@jupyterlab/services](https://www.npmjs.com/package/@jupyterlab/services) with empty functions. That happens in an npm [post install](https://github.com/microsoft/vscode-jupyter/blob/98d802e2c626a6767a38a552c41fa9e431cf8c3b/build/ci/postInstall.js#L19) hook. 

# Futures and what they mean
# Widgets
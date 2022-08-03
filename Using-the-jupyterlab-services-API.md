This page describes how the Jupyter extension uses the [@jupyterlab/services](https://www.npmjs.com/package/@jupyterlab/services) API to connect and control Jupyter kernels.

# What is it and why do we need it?

Jupyter [kernels](https://docs.jupyter.org/en/latest/projects/kernels.html#kernels) are processes that handle a set of messages called the [Jupyter Messaging Protocol](https://jupyter-client.readthedocs.io/en/stable/messaging.html) (or JMP for short).

In this diagram below, those messages are sent over the [0MQ](https://zeromq.org/get-started/?language=python#) portion.

![image](https://user-images.githubusercontent.com/19672699/182706796-3b2b7199-059e-4526-b060-038716e2c7ac.png)

We (the Jupyter Extension) need to send these messages to and from a Jupyter kernel. 

The Jupyter org has provided an [npm module](https://www.npmjs.com/package/@jupyterlab/services) to help us do just that. 

![image](https://user-images.githubusercontent.com/19672699/182707317-f083f73b-4739-47ef-85d6-04ffd759ee6e.png)


This npm module:

- Opens a [websocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) to the notebook server (see [raw vs jupyter](https://github.com/microsoft/vscode-jupyter/wiki/Raw-vs-Jupyter-Kernels) for what we do when not using a Jupyter server)
- Creates an [IKernelConnection](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html) interface for talking to the kernel
- Translates calls on the [IKernelConnection](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html) to [message](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernelmessage.imessage.html) structures
- Serializes the [message](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernelmessage.imessage.html) structures into a specific [wire-protocol](https://jupyter-client.readthedocs.io/en/latest/messaging.html#the-wire-protocol) that all kernels must implement
- Sends the serialized message over the [websocket](https://jupyter-kernel-gateway.readthedocs.io/en/latest/websocket-mode.html#websocket-resources) to the server. The server will multiplex the message to the correct [0MQ socket](https://zeromq.org/socket-api/).
- Deserializes result [messages](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernelmessage.imessage.html) from the [wire-protocol](https://jupyter-client.readthedocs.io/en/latest/messaging.html#the-wire-protocol) back into messages, which in turn get changed into [events](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html#iopubmessage) in javascript.

The npm module essentially handles all communication to and from a kernel so that javascript can treat the kernel like a local object. 

# How we use it
# Futures and what they mean
# Deserializing/Serializing
# Differences with raw
# Widgets
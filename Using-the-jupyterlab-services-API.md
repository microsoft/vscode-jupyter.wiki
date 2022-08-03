This page describes how the Jupyter extension uses the [jupyterlab/services] API to connect and control Jupyter kernels.

# What is it and why do we need it?

Jupyter [kernels](https://docs.jupyter.org/en/latest/projects/kernels.html#kernels) are processes that handle a set of messages called the [Jupyter Messaging Protocol](https://jupyter-client.readthedocs.io/en/stable/messaging.html) (or JMP for short).

[diagram of connecting to a kernel with zeromq and sending a message]

The Jupyter org has provided an [npm module]() to help with calling into a kernel from javascript. This npm module does the following:

- Opens a [websocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) to the Jupyter server (see [raw vs jupyter](https://github.com/microsoft/vscode-jupyter/wiki/Raw-vs-Jupyter-Kernels) for what we do when not using a Jupyter server)
- Creates an [IKernelConnection](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html) interface for talking to the kernel
- Translates calls on the [IKernelConnection](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html) to [message](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernelmessage.imessage.html) structures
- Serializes the [message](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernelmessage.imessage.html) structures into a specific [wire-protocol](https://jupyter-client.readthedocs.io/en/latest/messaging.html#the-wire-protocol) that all kernels must implement
- Deserializes the [message](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernelmessage.imessage.html) results from the [wire-protocol](https://jupyter-client.readthedocs.io/en/latest/messaging.html#the-wire-protocol) back into messages, which in turn get changed into [events](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html#iopubmessage) in javascript.

The npm module essentially handles all communication to and from a kernel so that javascript can treat the kernel like a local object. 

# How we use it
# Futures and what they mean
# Deserializing/Serializing
# Differences with raw
# Widgets
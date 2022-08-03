What is the difference between `raw` mode and `jupyter` mode for kernels? What reasons did we have to make this difference?

### `Jupyter' kernels

The jupyter organization provides a [server](https://jupyter-server.readthedocs.io/en/latest/) that allows for connecting to different kernels. Something like so:

<img src="https://user-images.githubusercontent.com/19672699/180885115-d9acc71b-e0cb-45c8-a0c0-cb2e0d78462d.png" height=400/>

In the jupyter extension, we call these [jupyter](https://github.com/microsoft/vscode-jupyter/tree/main/src/kernels/jupyter) kernels. 

To use them, we just create a connection settings object that describes the URI for the server and pass it to the [jupyterlab services](https://www.npmjs.com/package/@jupyterlab/services) API. The API will then allow us to:
- List existing kernels
- List existing sessions
- Start new kernels
- Execute code on those kernels

### `Raw' Kernels

What then are [raw kernels](https://github.com/microsoft/vscode-jupyter/tree/main/src/kernels/raw)? This is the same diagram but with raw kernels:

<img src="https://user-images.githubusercontent.com/19672699/180885774-09674dd2-5dd8-449f-97f0-5258c999558f.png" height=400/>

Raw kernels means talking directly to the kernel process instead of going through the jupyter server.

### How does raw work differently than Jupyter?

Given this kernelspec:
```json
{
 "argv": ["python3", "-m", "ipykernel_launcher",
          "-f", "{connection_file}"],
 "display_name": "Python 3",
 "language": "python"
}
```
A raw kernel will [launch](https://github.com/microsoft/vscode-jupyter/blob/main/src/kernels/raw/launcher/kernelLauncher.node.ts) the kernel directly. This means:
- Compute open ports on the local machine (part of the `{connection_file}` argument above)
- Compute the necessary environment (see more details [here](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#launchingstarting-kernels))
- Start the correct python process with the args in the `argv` setting
- Connect using the [zeromq](https://www.npmjs.com/package/zeromq) package to the ports opened
- Create a [raw websocket](https://github.com/microsoft/vscode-jupyter/blob/98d802e2c626a6767a38a552c41fa9e431cf8c3b/src/kernels/raw/session/rawSocket.node.ts#L37). This allows us to use the same  [jupyterlab services](https://www.npmjs.com/package/@jupyterlab/services) API to control the kernel. 
- Use a patched version of the [jupyterlab services](https://github.com/microsoft/vscode-jupyter/wiki/Using-the-jupyterlab-services-API) API to connect to those ports. Patched because we have to do our own serialization of the messages as the kernel expects the messages serialized, but the zeromq library doesn't do that on its own.

whereas a jupyter kernel will:
- Compute a [connection info](https://github.com/microsoft/vscode-jupyter/blob/98d802e2c626a6767a38a552c41fa9e431cf8c3b/src/kernels/jupyter/jupyterConnection.ts#L63) for the server URI
- Connect using a normal Web socket to the URI and the 'name' of the kernel. 

### Why use raw?

Why did we bother with this? All of those extra steps seem unnecessary when the `jupyter lab` services API is so simple.

There are a number of reasons:

| Reason   |     Description |
|----------|-------------|
| Direct connection is faster |  On windows, we found starting a python process takes up to 5 seconds. If we had to start jupyter first, that doubles the time. |
| Less things to install. | IPython and IPykernel are necessary to get a python kernel up and running. This is a lot less stuff than installing jupyter into a python environment. |
| Non python kernels. | Some kernels don't need python at all. We could support these kernels without having to install anything. There was a lot of customer [feedback](https://github.com/microsoft/vscode-jupyter/issues/1536#issuecomment-559168793) from other kernel owners around us having to install Jupyter to get our extension to work. | 
| Raw kernels fail faster. |Jupyter has its own logic to detect when a kernel goes down. By default it retries 5 times. This takes a lot longer than just having the process die as soon as we start it.|
| Raw kernels die with more information.| Jupyter (especially remote) does not return errors all the time when kernels fail to start. In the raw kernel case we have a lot more information in the stderr from the kernel starting up.|
| Raw kernels don't require adding custom kernelspecs for Jupyter to find.| Originally this was a problem because we thought we had to put them into the same directory as other kernelspecs, but now we can get Jupyter to find them elsewhere. But with raw we never need a kernelspec on disk. |
| Raw kernels use less CPU and less memory. |There's no middleman process in the way. That middleman can also start other processes on the side to handle other things it doesn't need to do in our scenario. With raw, there is only the kernel process.|
| Raw kernels don't need write permissions for folders| Jupyter requires kernelspecs and the location for a notebook to be writable |
| Raw kernels don't write notebook checkpoint files | [vscode-jupyter 6510](https://github.com/microsoft/vscode-jupyter/issues/6510) |
| Raw kernels can use [domain sockets](https://en.wikipedia.org/wiki/Unix_domain_socket). |Jupyter opens public ports on the machine. **Note** this was never implemented and is a theoretical advantage |
| Raw kernels are easier to setup environment variables. | Since the jupyter server starts with an environment, all kernels share this environment unless the kernelspec has an override. This means for a jupyter kernel, the kernel spec has to be updated just before running a kernel. In the raw case, we just compute the environment in memory and pass it to the raw kernel |
| Jupyter server flakiness | We consistently found startup issues when running jupyter in our CI tests. This seems to have calmed down, but anytime there's more code involved in a way to do something, there's more points of failure. Using raw eliminates a big chunk of code in the middle. |

### Why keep jupyter kernels around then?

We still support jupyter kernels for a number of reasons:

| Reason   |     Description |
|----------|-------------|
| ZeroMQ not supported everywhere | ZeroMQ uses native node modules, so we can't ship support for every OS out there. It also has some libstdc++ dependencies that may or may not be installed on a Unix machine. If we want to run everywhere, we need to use Jupyter sometimes |
| Remote| We support connecting to a remote server URI to allow people to bring their own hardware. In fact this is the only way web support works at the moment|


[IPyWidgets](https://ipywidgets.readthedocs.io/en/latest/user_guide.html) (both the default and custom widgets) are supported.

**TOC**
* [Kernel Syncing](#kernel-syncing)
* [Loading 3rd party source](#loading-3rd-party-source)
* [Debugging this mess](#debugging-this-mess)

## [Architecture and Challenges](https://github.com/microsoft/vscode-jupyter/wiki/IPyWidget-Architecture-Challenges)

# Architecture
IPyWidgets in general is a very complex piece of functionality hence requires a lot of moving parts and work to get it working in VS Code.
Following is a summary of what's involved in adding support for IPyWidgets in VS Code:
* The sample project https://github.com/jupyter-widgets/ipywidgets/blob/master/examples/web3 is used as a basis for hosting Widgets in VS Code.
   The source for that repo can be found here https://github.com/microsoft/vscode-jupyter-ipywidgets. More information about that repo can be found in the corresponding [README.md](https://github.com/microsoft/vscode-jupyter-ipywidgets/blob/main/README.md) file.
* The `Widget Manager` from `Jupyter Lab` is hosted in the UI layer (renderer).
* Introduce a kernel in the UI layer (renderer).
   Widget Managers are responsible for rendering widgets, and they require access to the kernel (`Kernel.IKernelConnection`).
   In VS Code the real kernel (`Kernel.IKernelConnection`) is hosted in the extension host process which does not have access to the UI layer (dom/renderer). 
   Thus, a kernel needs to be re-introduced in the UI layer.
* Synchronize kernel messages between the extension host & renderer process.
   Essentially the kernel in the UI layer is no different from the kernel in the extension host.
   Widgets can use this same kernel (`Kernel.IKernelConnection`) to execute code against the backend kernel and use all of its methods.
* Base Widgets sources are bundled and shipped with the VS Code extension.
   All built-in Widgets such as sliders, textboxes, and the like work out of the box.
* The UI layer (renderer) is sandboxed and does not allow execution and loading of resources from any arbitrary resource. 
   All 3rd party widget scripts are downloaded and saved into a specific location and then loaded into the UI layer (renderer).
* 3rd party scripts are loaded from the following 3 sources:
   - CDN (jsdelivr, unpkg)
   - Local file system
   - Remote Jupyter Server

# Legend (for diagrams)
* Widget Manager - This is the Jupyter Lab Widget manager found in the following package [@jupyter-widgets/jupyterlab-manager](https://www.npmjs.com/package/@jupyter-widgets/jupyterlab-manager). We have our own version we load from [here](https://github.com/microsoft/vscode-jupyter-ipywidgets/blob/main/src/manager.ts).
* Jupyter Lab Kernel - This is the Kernel connection interface found here [Kernel.IKernelConnection](https://jupyterlab.readthedocs.io/en/latest/api/interfaces/services.Kernel.IKernelConnection-1.html) in [@jupyter-widgets/jupyterlab-manager](https://www.npmjs.com/package/@jupyter-widgets/jupyterlab-manager)
* Jupyter Notebook - This is the Notebook (loosely refers to the UI component & all of the corresponding backend components) in Jupyter Notebooks associated with a single notebook file.
* Proxy Web Socket - Getting access to the Kernel connection interface [Kernel.IKernelConnection](https://jupyterlab.readthedocs.io/en/latest/api/interfaces/services.Kernel.IKernelConnection-1.html) from [@jupyter-widgets/jupyterlab-manager](https://www.npmjs.com/package/@jupyter-widgets/jupyterlab-manager) requires a WebSocket class. As VS Code doesn't always start Jupyter Servers, we end up providing an object that looks like a Web Socket object (hence the term proxy web socket). VS Code starts the kernel process and communicates with it using zmq using the `encode` and `decode` methods found in [@nteract/messaging/lib/wire-protocol](https://www.npmjs.com/package/@nteract/messaging)

# Kernel Syncing

Why do we need to do this? IPyWidgets require talking to a kernel within the UI. Since our kernel actually resides on the Extension side, we need to forward messages from our real kernel to a dummy kernel on the UI side:

![jupyter-kernel-sync](https://user-images.githubusercontent.com/1948812/96940246-10801480-1484-11eb-9c21-1ea3bbbaaac8.png)

We achieve this syncing by replacing the websocket in each kernel and making each one wait for the other. 

![jupyter-kernel-sync-withsockets](https://user-images.githubusercontent.com/1948812/96940243-10801480-1484-11eb-84c4-7f9a4065355f.png)

Under the covers this is done with two classes and bunch of messages between them.

On the UI side there's a file here:
* [kernel.ts](https://github.com/microsoft/vscode-jupyter/blob/2b726d6a5b2ab045bcf32e4691baebc820b29fc6/src/webviews/webview-side/ipywidgets/common/kernel.ts#L22)

This contains a ProxyKernel that listens for messages from the extension. It forwards these messages onto a real kernel implementation, making sure its state matches the state of the kernel on the extension side.

On the Extension side there's two files:
* [ipyWidgetMessageDispatcher.ts](https://github.com/microsoft/vscode-jupyter/blob/2b726d6a5b2ab045bcf32e4691baebc820b29fc6/src/kernels/ipywidgets-message-coordination/ipyWidgetMessageDispatcher.ts#L32)   
* [JupyterWebSocket](https://github.com/microsoft/vscode-jupyter/blob/2b726d6a5b2ab045bcf32e4691baebc820b29fc6/src/kernels/jupyter/session/jupyterRequestCreator.node.ts#L52)

The IPyWidgetMessageDispatcher takes messages from the extension's kernel and forwards them onto the UI side. It accomplishes this by adding a couple of hooks into the JupyterWebSocket. 
- Send Hook - this hook listens to when the extension is sending a message to the real kernel. This hook allows us to setup the kernel on the UI side to have the same set of [futures](https://github.com/jupyterlab/jupyterlab/blob/b57ec962a7b8cda65bb89a72223f195564f8387a/packages/services/src/kernel/future.ts) that we have on the extension side. This is necessary so that message hooking on the UI side finds those futures. Message hooks are used in a number of ipyWidgets to control data and where it's displayed.
- Receive Hook - this hook listens to messages that come back from the real kernel but before the extension receives them. We send each message to the UI side so that any listeners for messages in the UI will get them before we use them in the extension. This is necessary so that events in the UI (which can generate more requests) happen before the extension finishes a request.

This sequence diagram outlines how that works:

![image](https://user-images.githubusercontent.com/19672699/181362807-8abbf1e8-b972-40f4-bf9a-ad2796d7b0f2.png)

<!-- Generated at sequencediagram.org with the following source:

title Proxy Kernel Messages

participantgroup #lightblue **Webview**
participant Widget
participant ProxyKernel
end
participantgroup #lightpink **Extension**
participant IPyWidgetMessageDispatcher
participant CellExecution
participant Kernel
end
IPyWidgetMessageDispatcher->Kernel:addHook
CellExecution->Kernel:requestExecute
Kernel->IPyWidgetMessageDispatcher:<background:#white>hooked 'execute' message
IPyWidgetMessageDispatcher->ProxyKernel:<background:#white>'execute' message
ProxyKernel->ProxyKernel:create future
ProxyKernel->Widget:onIOPubMessage
Widget->ProxyKernel:registerCommTarget
ProxyKernel->IPyWidgetMessageDispatcher:<background:#white>'register commtarget' message
IPyWidgetMessageDispatcher->Kernel:registerCommTarget
ProxyKernel->IPyWidgetMessageDispatcher:<background:#white>'execute' message response
IPyWidgetMessageDispatcher->Kernel:<background:#white>Hook finished
Kernel->CellExecution:'execute' message
note over Kernel:Execution messages start coming in
Kernel->IPyWidgetMessageDispatcher:<background:#white>hooked 'comm' message
IPyWidgetMessageDispatcher->ProxyKernel:<background:#white>'comm' message
ProxyKernel->Widget:onCommMessage
-->

The hooks allow the proxy kernel to handle messages before the CellExecution layer does. This allows the UI to register comm targets and other hooks prior to any output messages coming through.

# Loading 3rd party source

Besides kernel syncing, IPyWidgets requires loading JS files into the UI that are not shipped with our extension. We handle this with some special hooks when we create our UI side WidgetManager.

**These hooks essentially do the following:**
1. Try loading the widget source from memory. This works for the standard jupyter widgets. 
1. Try loading the widget source from a known CDN (as of right now we're using https://www.jsdelivr.com/ & https://unpkg.com) if the user is okay with that.
1. Try loading the widget from where jupyter finds it as best we can (this has problems with dependencies not getting loaded)
1. Try loading the widget from remote Jupyter Notebook (<url>/nbextensions/<widget>/index.js). Though this doesn't work with Jupyter Labs.

**Loading Widgets and registering with requirejs**
<details><summary>Diagram</summary>
<p>
# To recreate, open an issue and paste this code into the issue. Wikis don't support mermaid yet but issues do.
```mermaid
sequenceDiagram
    participant WidgetManager
    participant Notebook (WebView)
    Notebook (WebView)->>WidgetManager: Render Widget
    WidgetManager->>Notebook (WebView): Request Widget Source
    Notebook (WebView)->>IPyWidgetScriptSource: Request Widget Source
    IPyWidgetScriptSource<<->>ScriptUriConverter: Convert to Webview URI
    IPyWidgetScriptSource->>Notebook (WebView): Return converted Widget Source
    loop RequireJs
        Notebook (WebView)->>Notebook (WebView): Register Scripts with requirejs
    end
    Notebook (WebView)->>WidgetManager: Return Widget Source
    loop Load Widget
        WidgetManager->>WidgetManager: Load using requirejs
    end
    Note right of WidgetManager: If widget is not <br/>registered, then <br/>loading will fail, <br/>and error displayed.
```
</p>
</details>

![image](https://user-images.githubusercontent.com/19672699/181341883-e7bc4d2a-31e3-41ee-a0fd-17be7472c135.png)

**Loading from various sources**
<details><summary>Diagram</summary>
<p>
```mermaid
sequenceDiagram
    participant IPyWidgetScriptSource
    participant CDN
    participant LocalFS
    participant RemoteJupyter
    IPyWidgetScriptSource->>CDN: Request Widget Source
    loop Look for Widget
        CDN->>CDN: jsDelivr.com
        CDN->>CDN: unpkg.com
    end
    CDN->>IPyWidgetScriptSource: Return Widget Source
    Note right of IPyWidgetScriptSource: If we got everything <br/>return to WebView. <br/>Else try others.
    IPyWidgetScriptSource->>LocalFS: Request Widget Source
    loop Look for Widget
        LocalFS->>LocalFS: Look for widgets in <python> folder.
    end
    Note right of LocalFS: If widgest are found<br/>copy .js to <br/><extenions>/tmp <br/>folder. Requirement <br/>of WebView
    LocalFS->>IPyWidgetScriptSource: Return Widget Source
    Note right of IPyWidgetScriptSource: If we got everything <br/>return to WebView. <br/>Else try others.
    IPyWidgetScriptSource->>RemoteJupyter: Request Widget Source
    loop Look for Widget
        RemoteJupyter->>RemoteJupyter: Look for widgets in <br/><url>/nbextension/<widget>/index.js
    end
    RemoteJupyter->>IPyWidgetScriptSource: Return Widget Source
```
</p>
</details>

![Screen Shot 2020-04-10 at 12 58 50](https://user-images.githubusercontent.com/1948812/79019377-0ff8df80-7b2b-11ea-8784-0bb0a653129b.png)

**Notes:**
* The widget sources located from (CDN/localFS/remote jupyter) needs to be registered with `requirejs`.
	* IPyWidgets uses `requirejs` to locate/load widget sources.
* Loading from local file system (widgets located in `<python sysprefix>/share/jupyter/nbextensions/<widget>`) does not always work due to the fact that:
    * Widgets might have other dependencies defined in `extension.js`. (`extension.js` is the main entrypoint for the widget UI in jupyter. It usually has an `index.js` as well)
    * Widgets might have style sheets embedded in `extension.js` file.
	* Loading `extension.js` is not possible due to the following reasons:
		* It is specific to jupyter lab/notebooks.
		* These files can add module dependencies only available in jupyter lab/notebooks `require(["jupyterlab/ui", etc])`
		* These files expect DOM elements to be available that are available in jupyter lab/notebooks.
		* Some widgets do not have plain js in `extension.js`, they have js as strings that gets evaluated.
* Loading from remote Jupyter server doesn't work in the case of Jupyter Labs.
	* Jupyter labs creates new bundles as and when widgest (python packages) are installed.

### Two widget managers

To add more confusion to how this all works, there are actually 2 WidgetManagers.
- [Jupyter Extension WidgetManager](https://github.com/microsoft/vscode-jupyter/blob/64c92a8dc4068961be5ef5d9a88b39374553cc40/src/webviews/webview-side/ipywidgets/common/manager.ts#L26)
- [IPyWidget NPM WidgetManager](https://github.com/microsoft/vscode-jupyter-ipywidgets/blob/main/src/manager.ts)

What's the difference?

#### Jupyter Extension Widget Manager
The Extension's WidgetManager is a wrapper around the npm WidgetManager. It provides the messaging infrastructure in order to forward messages appropriately from the inner WidgetManager to the Extension host. 

![image](https://user-images.githubusercontent.com/19672699/181349292-8aff92a6-5645-4db0-9ea3-b85ddfd451d7.png)

Most of its functionality is then forwarded onto the inner Widget Manager. 

#### inner (separate npm package) WidgetManager

This WidgetManager actually handles the rendering of widgets. It's a subclass of [@jupyter-widgets/jupyterlab-manager](https://www.npmjs.com/package/@jupyter-widgets/jupyterlab-manager) that allows us to hook loading of the widget class objects. This is where our custom script loading is injected.

# Debugging this mess
If for some reason ipywidgets isn't working, the way to debug this is to :

1. Setup logpoints in the extension side in either jupyterNotebook.ts onHandleIOPub or in the send/receive hooks setup in ipyWidgetDispatcher. (The ipyWidgetDispatcher hooks are at a lower level)
1. Setup similar logpoints in the kernel.ts file on the UI side
1. Run your scenario
1. Compare the messages each side gets and the order.

Alternatively you might also run 'jupyter lab' or 'jupyter notebook' with the same code and see what the difference is their implementation. Generally you can set breakpoints in chrome in their kernel implementation too.

# Architecture

Due to the complex nature of IPyWidgets, writing highlevel unit tests isn't sufficient. We have end to end tests that test the following functionality:
* Rendering widgets
* Interacting with interactive widgets (verifying updates to the UI)
* Rendering & interaction of complex 3rd party widgets such as matplotlib, ipyvolume, ipysheets, etc.

Note: A large number of the tests haven't been migrated to support the new Notebook UI in vscode. This is currently a WIP.

<details><summary>Outdated</summary>

# Basic classes involved
There are some basic parts involved in IPyWidgets support

## Extension side
On the extension side, there's a number of classes involved in talking to jupyter:

![jupyter-notebook](https://user-images.githubusercontent.com/1948812/96940247-10801480-1484-11eb-865a-53d51041de49.png)

IPyWidgets is supported by rewiring the WebSocket in the picture above like so:

![jupyter-ipywidget-socket](https://user-images.githubusercontent.com/1948812/96940242-0fe77e00-1484-11eb-805b-090d9dcb2f58.png)

This websocket rerouting allows us to intercept both inbound and outbound messages to the kernel. 

</details>


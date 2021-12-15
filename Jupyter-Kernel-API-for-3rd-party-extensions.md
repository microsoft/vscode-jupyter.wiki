Third party extensions can now enumerate all of the Jupyter kernels, start a kernel and execute code against the kernels.
The API kernel exposed conforms to the [Kernel.IKernelConnection](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html) API provided by [@jupyter/services](https://www.npmjs.com/package/@jupyterlab/services) package found [here](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html)

The API exposed provides the following functionalities:
* Enumerate kernel specifications
* Enumerate active kernels (local and remote)
* Ability to connect to an active kernel (remote)
* Ability to start a kernel
* Ability to get an instance of the active kernel as [Kernel.IKernelConnection](https://jupyterlab.readthedocs.io/en/stable/api/interfaces/services.kernel.ikernelconnection-1.html) 

All of the types are exposed in the following [type definition file](https://github.com/microsoft/vscode-jupyter/blob/insiderAPI/src/client/api/extension.d.ts)

**Sample:**
```typescript
import { extensions } from 'vscode';

const jupyter = extensions.getExtension<JupyterApi>('ms-toolsai.jupyter');
await jupyter.activate();
const kernelService = await jupyter.exports.getKernelService();

// Use the methods in kernelService
kernelService.start(.....)
```
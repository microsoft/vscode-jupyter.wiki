[Kernel Specs](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#kernel-specs)  
[Finding/listing Kernelspecs](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#findinglisting-kernelspecs)  
[Launching/Starting Kernels](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#launchingstarting-kernels)  
[Jupyter Extension](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#jupyter-extension)  
[Notes](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#notes)

## [Kernel Specs](https://jupyter-client.readthedocs.io/en/stable/kernels.html#kernel-specs)
Contains information used to start a kernel process. Here's a sample kernel spec file:
```json
{
 "argv": ["python3", "-m", "ipykernel_launcher",
          "-f", "{connection_file}"],
 "display_name": "Python 3",
 "language": "python"
}
```

The instructions necessary to run a Kernel Process is as simple as run `python3` executable with the arguments `-m ipykernel_launcher -f {connection_file}`
There's only on language. Hence if a kernel supports more than one language, tough luck, you can only specify one language.
But that doesn't mean a kernel cannot support multiple langauges.

The runtime and the kernel language need not be the same. E.g. you can build a kernel that supports powershell in [.NET](https://github.com/dotnet/interactive) as well as [Python](https://github.com/vors/jupyter-powershell).
Thus you can have a kernel that requires python, but runs Powershell in the notebook cells. Similarly there are other kernels written in Python that support non-python.

## Finding/listing Kernelspecs
* [Global Kernelspecs](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#1-global-kernelspecs)
* [Python Environment specific Kernelspecs](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#2-python-environment-specific-kernelspecs)
* [Remote Kernel specs](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#3-remote-kernel-specs)
* [Listing Python Environments as Kernels](https://github.com/microsoft/vscode-jupyter/wiki/General-overview-of-Kernel-Discovery-&-Execution-in-Jupyter-(&-extension)#4-listing-python-environments-as-kernels)

### 1. Global Kernelspecs
They are located in specific folders (see here https://jupyter-client.readthedocs.io/en/stable/kernels.html#kernel-specs).
Lets call these `global kernels`. To find these kernels we don't need the Python runtime at all.

For instance on a Mac if you place the following kernel in the folder `~/Library/Jupyter/kernels/dummyName` it will show up in Jupyter, even if the run time doesn't exist.
Here's the sample kernelspec
```json
{
 "argv": ["bogus", "-f", "{connection_file}"],
 "display_name": "Hello World",
 "language": "made_up"
}
```

Thus, registering kernels with Jupyter is super easy and jupyter looks for kernels on the file system in very specific locations.

### 2. Python Environment specific Kernelspecs

Along with the static location for global kernel specs, its possibel to have kernel specs that are specific to each Python environment.
Assume you have a Python environment `PythonA`, you can have kernels in the following location:
`<PythonA Environment Location>/share/jupyter/kernels`.
Similarly if you had an environment named `PythonB`, then you'd have kernels in:
`<PythonB Environment Location>/share/jupyter/kernels`.

By default you'll always find a `Python3` kernelspec under the above folder. This kernel spec merely launches the corresponding Python environment as a kernel.

**Examples of such non-python kernels** 
* BeakerX has plenty (see here https://github.com/twosigma/beakerx)
    * Java, SQL, Scala, etc

### 3. Remote Kernel specs

When connecting to a remote Jupyter server, we can start kernels on the remote server by using the kernel specs available on the remote machine.
This is done via the [Jupyter Lab API](https://jupyterlab.readthedocs.io/en/stable/api/modules/services.html) exposed by the [@jupyterlab/services](https://www.npmjs.com/package/@jupyterlab/services) package.

The kernel is started using the APIs provided by the same package.

### 4. Listing Python Environments as Kernels
**Note: This is very specific to the Jupyter extension**

Assume a user does not have Jupyter installed, but has Python, but would like to run some code against the Python kernel.
For such a situtation it isn't necessary to register a Python kernel at all, just to start a Python kernel.
In such situations we create the kernel specification but this isn't persisted on disc, when it comes to starting the kernel we start the Python process the same way as we start a reguler Python kernel which has a Kernelspec json on disc (mentioned earlier, to start a kernel all we need is the CLI to start a process, and we know how to start Python kernels, hence the JSON file doesn't need to exist on disc).

**Exception:** There is one exception to this. In some rare cases we do persist the JSON file to disc and we install Jupyter on the users machine and get Jupyter application to start the kernel (just as we get remote Jupyter servers to start a kernel).

## Launching/Starting Kernels
* Each kernel open 5 ports 
* The CLI used to start a kernel is found in kernelspec.argv
* Generally starting the process using the argv is sufficient.
* Python kernels, such as those belonging to a Conda environment must be started by first activating the conda environment.
    * Assumne we have a kernel named `Python3` under a Conda environment with the argv as `['python', '-m', 'ipykernel_launcher', ....`
    * This should be started by first activating the conda environment & then starting that kernel within the context of that conda environment.
    * I.e. activate conda environment, then scrape the environment variables for the process. Next start the kernel using those environment variables.
    * This is required so that the Python kernel will inherit the same environment variables available when you launch python after activating the conda environment.
    * If this isn't done, then majority of the time python packages will not work (cannot be loaded as paths have not been setup properly, etc)
    * Summary - For Conda environments, we must first activate the conda environment before launching the kernel.
* Some non-python kernels such as `Java` kernel from [beakerx](https://github.com/twosigma/beakerx) are located within the Python environment
    * The argv for the java kernel is `['java', '-cp', ...]`
    * If we attempt to run this, it will not work, as the `java` executable is not in a globally accessibel location.
    * When installing this kernel, the `java` executable is stored in the `Conda Environment`.
    * To get to this path, the conda environment needs to be activated.
    * Hence running non-python kernels created in a Conda Environment also require activation of the Conda environment.
* Remote kernels are started using the [Jupyter Lab API](https://jupyterlab.readthedocs.io/en/stable/api/modules/services.html) exposed by the [@jupyterlab/services](https://www.npmjs.com/package/@jupyterlab/services) package.

## Jupyter Extension
* List all global kernelspecs
* List all Python environments as kernels (so user can just run those)
  * List kernelspecs under each Python environment as kernels as well

#### How does Juptyer extension search for kernels
* Step 1 - List all global kernel specs
* Step 2 - Ask Python Extension for all interpreters
  * Python extension has the know-how to locate interpreters
* Step 3 - In Jupyter, iterate through each interpreter and look for kernel specs in `<interpreter>/share/jupyter/kernels`
  * List each of these kernels, but also keep track of their association
* Step 4 - List all Python interpreters as a kernel 
  * This allows users to view Python environments as kernels and run code against them as though they were Jupyter kernels.

#### How does Juptyer extension start a kernel
* If starting a global (non-python) kernel spec, then start it using the CLI as defined in `argv` of the kernelspec
* If starting a Python kernel spec 
  * Then launch the python executable using the `argv` defined in the kernelspec
  * (this is almost identical to how we start non-python kernels)
* If starting a non-Python kernel spec owned by a Python environment (such as a Conda env)
  * Then launch the python executabled that owns this kernel spec (e.g. Beakerx java kernel that belongs to a Conda environment)
  * Scrap the environment variables of this process (this code is in Python extesnion)
  * Launch the using the CLI as defined in `argv` of the kernelspec, but with the env variables extracted earlier
  * This above process replicates the user:
    * Opening a terminal
    * Activating the Python env in the terminal
    * Running the non-python kernel (at this point terminal has the activated Python env variables loadeded)

## Notes:
* Python Environments

Python packages are stored in multiple locations, generally stored in a directory under the Python enviornment.
E.g. if you have an Python environment named `PythonA`, you'll have your python pakcages stored in `<PythonA Environment Directory/libs/...>`. The exact folder structure isn't relevant.
What is important is the fact that packages installed in PythonA will not be available in PythonB (note its possible to install them globally as well).

I.e. its similar to node.js, you can have separate `node_modules` folders. However in Python, (generally) these `node_module` folders sit right inside the individual environment.

* Jupyter
Jupyter is a pthon package, installed into a Python environment.
You can have multiple python environments, PythonA, PythonB, Conda Environment A, Conda Envioronment B, etc..

* IPyKernel
This is the Python package that supports the kernel protocol and is installed into a Python environment. 
I.e. to launch a Python process as a kernel, this package is required.
All we need to do is run this package in the python environment at let that handle the event loop, its similar to launching a language server or the like for VS Code.

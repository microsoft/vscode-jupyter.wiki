TODO:
* Review 
https://github.com/microsoft/vscode-jupyter/wiki/FAQ---(Frequently-Asked-Questions)
TODO:
* Kernel doctor use IPython console to replicate issues

## What to do when things don't work as expected?
We're sorry you're having trouble and looking for a solution here. 
This document tries to help users get unblocked when running into issues.  
Hopefully the following simple checklist would suffice:
* [Verify you are on the latest version of VS Code and Jupyter extension.](https://github.com/microsoft/vscode-jupyter/wiki/Verify-you-are-on-the-latest-version-of-VS-Code-and-Jupyter-extension)
* The issue may have already been fixed, please consider trying the [pre-release](https://code.visualstudio.com/updates/v1_63#_pre-release-extensions) version of the Jupyter extension.
* Try updating the packages to the latest version.
If this isn't possible try creating a new environment (virtual environment or a Conda environment) and try again.
* Verify you are not using an outdated/unsupported version of Python (see here https://endoflife.date/python)
* Please review some of the below sections to try and get the issue resolved.

If all else fails, consider Ask [question on the discussion channel](https://github.com/microsoft/vscode-jupyter/discussions/new) or [file an issue](https://github.com/microsoft/vscode-jupyter/issues/new/choose) and we'd be happy to help you get unblocked.

## Cannot find my kernel

* Confirm the Python extension has been installed when working with Python kernels.
* If the Python Environment cannot be found in the list of kernels, verify this is listed in the list of Python Interpreters you get when you select the command `Python: Select Interpreter`.
    If the Python environment in question is not listed in there either, then its unlikely to be listed in the list of Kernels. Please file an issue against the [Python extension](https://github.com/microsoft/vscode-python) [here](https://github.com/microsoft/vscode-python/issues/new/) and we'll be happy to look into this issue and get you unblocked.



## Cannot start a kernel (cannot run a single cell)
* [Running cells with 'Python 3.8.12 ('.venvClean': venv)' requires ipykernel package](https://github.com/microsoft/vscode-jupyter/wiki/IPyKernel-and-other-dependencies-are-not-installed)
* [The kernel failed to start due to an error with the Win32api module. Consider (re) installing this module.](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-failures-related-to-win32api-module)
* [The kernel failed to start as the dll 'xyz' could not be loaded.](https://aka.ms/kernelFailuresDllLoad)
* [The kernel failed to start as a dll could not be loaded.](https://aka.ms/kernelFailuresDllLoad)
* [The kernel failed to start due to an outdated version of IPython. Consider updating this module to the latest version.](https://aka.ms/kernelFailuresOldIPython)
* [The kernel failed to start due to an outdated version of IPyKernel. Consider updating this module to the latest version.](https://aka.ms/kernelFailuresOldIPyKernel)
* [The kernel failed to start due to an error with the 'pyzmq' module. Consider re-installing this module.](https://aka.ms/kernelFailuresPyzmq)
* [The kernel failed to start as 'xyz' could not be imported from 'abc'.](https://aka.ms/kernelFailuresModuleImportErrFromFile)
* [The kernel failed to start as the module 'xyz' could not be imported.](https://aka.ms/kernelFailuresModuleImportErr)
* [The kernel failed to start due to the missing module 'xyz'. Consider installing this module.](https://aka.ms/kernelFailuresMissingModule)
* [Failed to start Jupyter in the environment 'xyz' possibly due to an outdated version of 'traitlets'. Consider updating the 'traitlets' module to '5.1.1' or later.](https://aka.ms/kernelFailuresJupyterTrailtletsOutdated)
* [The file 'xyz.py' seems to be overriding built in modules and interfering with the startup of the kernel. Consider renaming the file and starting the kernel again](https://aka.ms/kernelFailuresOverridingBuiltInModules)
* [ipykernel & other dependencies are installed, yet I am asked to install these dependencies](https://github.com/microsoft/vscode-jupyter/wiki/IPyKernel-&-other-dependencies-are-installed,-yet-I-am-asked-to-install-these-dependencies)
* [Kernels fail to start as ports are blocked](https://github.com/microsoft/vscode-jupyter/wiki/Kernels-fail-to-start-as-ports-are-blocked)

### [Known issues] (https://github.com/microsoft/vscode-jupyter/discussions/9117)

For a full list of all known issues, please see the list of [issues here](https://github.com/microsoft/vscode-jupyter/issues).  
Please up-vote these issues to help us prioritize getting these addressed.  

## General execution failures
* Python packages do not load
    * Verify the python package has been installed
... shell/python commands
    * Verify the python package can be loaded in the REPL
... shell/python commands
    * Verify the right kernel (Python environment) has been used to run the notebook. 
... import sys... sys.executable
* Kernel crashes when running some code
    * Verify you do not have any python files that could potentially override built-in modules such as `os.py`, `random.py`, `email.py`, and the like.
.. what are built in modules, how to find them, and what to do.
    * Verify the kernel does not always crash, and only crashes when running a specific cell or using a specific kernel. This helps narrow down the issue to a specific package or environment.
    * It has been observed that some packages (such as `tensorflow`) if incorrectly installed or found to be outdated, can result in the kernel crashing.
.. instructions to properly install tensorflow
    * Please verify the same code runs successfully in Jupyter Notebooks or Jupyter Lab. If it fails there too, please consider updating the packages to the latest versions or filing an issue against the corresponding repo or the like.
.. instructions for installing jupyter and testing the output..
    * Review the output in the `Jupyter` output panel to understand why the kernel may have crashed. The logs generally point to a Python package that caused the kernel to crash.
... instructions for jupyter output panel & how to get to it..
* [Built in modules overridden by user code](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-Kernel-due-to-built-in-modules-being-overridden-by-user-code)
   .. Remove this, but ensure the target page has details on what user needs to do      


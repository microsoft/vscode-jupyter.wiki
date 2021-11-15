* [Built in modules overridden by user code](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Startup-Failures/_edit#built-in-modules-overridden-by-user-code)
* [Module not installed](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Startup-Failures/_edit#module-not-installed)
* [Failure to import modules](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Startup-Failures/_edit#failure-to-import-modules)
* [Dll load failures](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Startup-Failures/_edit#dll-load-failures)
* [Errors with Win32api module](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Startup-Failures/_edit#errors-with-win32api-module)
* [Errors with pyzmq module](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Startup-Failures/_edit#errors-with-pyzmq-module)
* [Outdated version of IPython](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Startup-Failures/_edit#outdated-version-of-ipython)
* [Outdated version of IPyKernel](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-Startup-Failures/_edit#outdated-version-of-ipykernel)

**Notes:**
* All error information can be found in the Jupyter output panel accessed via the the command `Jupyter: View Outupt`.
* When installing packages always consider using `%pip install` instead of `!pip install` in the cells. 
* When installing packages into conda environments consider using `%conda install` instead of `!conda install` in the cells.
* Always activate the terminal with the environment associated with the Kernel.



## Built in modules overridden by user code

Python kernels can fail to start if files such as `os.py` or `random.py` are created in the workspace folder.

Python too has built in modules such as `os` and `random`, thus when such files are placed in a directory that Python looks for modules, these get loaded instead of the built in modules. As a result the Python run time behaviour is unexpected and in most cases kernels would fail to start successfully.

Note, there are situations when users would want to overwrite such built in modules, however defining such a use case is beyond the scope of this WIKI.
When creating such files, please be mindful of how the python runtime loads modules and how it can impact running of kernels.

### Recommended solution
Please consider renaming the module so that it doesn't conflict with built in modules, e.g. rename `random.py` to `random_.py` or `my_random.py` or other.
For more information about Python modules, please see [Modules](https://docs.python.org/3/tutorial/modules.html) and [Importing Modules](https://docs.python.org/3/library/modules.html) 

## Module not installed

Python kernels can fail to start if some modules such as `pytprocess` `ipykernel`, `pyzmq`, etc are not installed.

### Recommended solution
* Please consider installing the missing modules.
* If they have already been installed, its possible it hasn't been installed correct, hence try the reinstall option as follows:
    * `python -m pip install <xyz> -U --fore-reinstall`
    * `conda install --name <environment name> --update-deps --force-reinstall` (if using Conda environments)


## Failure to import modules

Python kernels can fail to start if some modules such as `pytprocess` `ipykernel`, `pyzmq`, etc fail to load due to improper installation, or upgrading one module and not the related dependencies or the like.

### Recommended solution

* Please consider installing the modules that could not be imported.
* If they have already been installed, its possible it hasn't been installed correct, hence try the reinstall option as follows:
    * `python -m pip install <xyz> -U --fore-reinstall`
    * `conda install --name <environment name> --update-deps --force-reinstall` (if using Conda environments)


## Dll Load Failures

Python kernels can fail to start if some dlls such as `Win32api` fail to load.

### Recommended solution

* Please consider installing the modules that could not be imported.
* If they have already been installed, its possible it hasn't been installed correct, hence try the reinstall option as follows:
    * `python -m pip install <xyz> -U --fore-reinstall`
    * `conda install --name <environment name> --update-deps --force-reinstall` (if using Conda environments)


## Errors with Win32api module

Python kernels can fail to start due to errors related to the Win32api module.

### Recommended solution

* Based on the above links, installing `pywin32` using pip (`python -m pip install pywin32`) seems to have resolved this for some.
    * https://github.com/jupyter/notebook/issues/4980
    * https://stackoverflow.com/questions/58612306/how-to-fix-importerror-dll-load-failed-while-importing-win32api


## Errors with pyzmq module

Python kernels can fail to start due to errors related to the [pyzmq](https://pyzmq.readthedocs.io/en/latest/) module. This module is used by the Jupyter kernel for all communications using the [ZeroMQ](https://zeromq.org/) protocol.

### Recommended solution

* Please consider installing the `pyzmq` module.
* If they have already been installed, its possible it hasn't been installed correct, hence try the reinstall option as follows:
    * `python -m pip install pyzmq -U --fore-reinstall`
    * `conda install -c anaconda pyzmq --name <environment name> --update-deps --force-reinstall` (if using Conda environments)


## Outdated version of IPython

Python kernels can fail to start due to the use of outdated versions of IPython.

### Recommended solution

* Please consider updating the `IPython` module to the latest version.

## Outdated version of IPyKernel

Python kernels can fail to start due to the use of outdated versions of IPyKernel.

### Recommended solution

* Please consider updating the `IPyKernel` module to the latest version.
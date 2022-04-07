Jupyter Kernels can crash for a number of reasons (incorrectly installed or incompatible packages, unsupported OS or version of Python, etc) and at different points of execution phases in a notebook.
The two distinct phases are [Starting a Kernel](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-crashes/_edit#cannot-run-a-single-cell-kernel-fails-to-start) for the first time and [Running a cell](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-crashes/_edit#some-cells-run-successfully-however-kernel-crashes-after-running-another-cell) after a kernel has been started.
This page categorizes failures in to the above two categories to aid users in identifying causes for kernel crashes with the intention of being able to address those issues.

**Majority of these failures can be attributed to one or more of the following conditions:**
* Missing dependencies
* Misconfigured or corrupted Python environment
* Incorrectly installed Python packages
* Incompatible Python packages
* Some times, but rarely caused by bugs in Python packages used by Jupyter
* Unsupported version of Python or OS (its possible the version of Python is still new and the packages haven't been udpated to support these new versions) 


# Some cells run successfully, however Kernel crashes after running another Cell

It has been observed that the most common cause (if not the only cause) of failures for random kernel crashes after it has started is due to incorrectly installed packages. For instance we've found that kernels can crash if `tensorflow` has been incorrectly installed.

* [Kernel crashes when using tensorflow](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-crashes-when-using-tensorflow)
* [Kernel crashes when using numpy](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-crashes-when-using-numpy)
* [Kernel crashes when using fastparquet](https://github.com/microsoft/vscode-jupyter/wiki/Kernel-crashes-when-using-fastparquet)

# Cannot run a single cell (Kernel fails to start)

* [IPyKernel and other dependencies are not installed](https://github.com/microsoft/vscode-jupyter/wiki/IPyKernel-and-other-dependencies-are-not-installed)
* [Outdated version of IPython](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-the-use-of-outdated-IPython-module)
* [Outdated version of IPyKernel](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-the-use-of-outdated-IPyKernel-module)
* [Failure to start kernel due to missing package pip](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-missing-package-pip)
* [Failure to start kernel when using Conda Environments](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-when-using-Conda-Environments)
* [ipykernel & other dependencies are installed, yet I am asked to install these dependencies](https://github.com/microsoft/vscode-jupyter/wiki/IPyKernel-&-other-dependencies-are-installed,-yet-I-am-asked-to-install-these-dependencies)
* [Built in modules overridden by user code](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-Kernel-due-to-built-in-modules-being-overridden-by-user-code)
* [Module not installed](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-Kernel-due-to-Modules-not-installed)
* [Failure to import modules](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-failures-in-importing-modules)
* [Dll load failures](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-failures-in-loading-Dlls)
* [Errors with Win32api module](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-failures-related-to-win32api-module)
* [Errors with pyzmq module](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-failures-related-to-pyzmq-module)
* [Kernels fail to start as ports are blocked](https://github.com/microsoft/vscode-jupyter/wiki/Kernels-fail-to-start-as-ports-are-blocked)
* [Cell fails to complete execution when using IPython 8.0 and pygments < 2.4.0](https://github.com/microsoft/vscode-jupyter/issues/8786)

**Notes:**
* All error information can be found in the Jupyter output panel accessed via the the command `Jupyter: View Outupt`.
* When installing packages always consider using `%pip install` instead of `!pip install` in the cells. 
* When installing packages into conda environments consider using `%conda install` instead of `!conda install` in the cells.
* Always activate the terminal with the environment associated with the Kernel.

**Known issues**  
Please up-vote these issues to help us prioritize getting these addressed.  
* A full list of all known issues can be found [here](https://github.com/microsoft/vscode-jupyter/issues).  
* The `OCAML` kernel does not work  ([#8897](https://github.com/microsoft/vscode-jupyter/issues/8897))
* Kernels using `32-bit` Python environments installed via `conda` does not work ([#9134](https://github.com/microsoft/vscode-jupyter/issues/9134))
* `xeus` Python kernel is currently not supported (hence hidden) ([#5469](https://github.com/microsoft/vscode-jupyter/issues/5469))


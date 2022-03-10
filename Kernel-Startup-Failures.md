* [Built in modules overridden by user code](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-Kernel-due-to-built-in-modules-being-overridden-by-user-code)
* [Module not installed](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-Kernel-due-to-Modules-not-installed)
* [Failure to import modules](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-failures-in-importing-modules)
* [Dll load failures](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-failures-in-loading-Dlls)
* [Errors with Win32api module](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-failures-related-to-win32api-module)
* [Errors with pyzmq module](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-failures-related-to-pyzmq-module)
* [Outdated version of IPython](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-the-use-of-outdated-IPython-module)
* [Outdated version of IPyKernel](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-the-use-of-outdated-IPyKernel-module)
* [Failure to start kernel due to missing package pip](https://github.com/microsoft/vscode-jupyter/wiki/Failure-to-start-kernel-due-to-missing-package-pip)

**Notes:**
* All error information can be found in the Jupyter output panel accessed via the the command `Jupyter: View Outupt`.
* When installing packages always consider using `%pip install` instead of `!pip install` in the cells. 
* When installing packages into conda environments consider using `%conda install` instead of `!conda install` in the cells.
* Always activate the terminal with the environment associated with the Kernel.

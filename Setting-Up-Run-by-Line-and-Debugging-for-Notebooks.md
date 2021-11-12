The Run by Line and Debugging features for Python notebooks requires ipykernel v6.0.0 or greater to be installed in the notebook's kernel.

### Anaconda
1. Use Anaconda Navigator or an Anaconda prompt to install ipykernel into your desired notebook environment. 
1. Close and reopen VS Code and your desired notebook. The `Developer: Reload Window` command works well for this.

### Pip
1. Open a Python terminal and activate your desired notebook environment.
1. Run `pip install -U ipykernel`
1. Close and reopen VS Code and your desired notebook. The `Developer: Reload Window` command works well for this.

### Troubleshooting
1. Ensure that ipykernel version 6.0.0 or greater is installed in the environment you're using for your notebook. Execute the following code snippet to check:
```python
import ipykernel
ipykernel.__version__
```
1. Ensure you're using VS Code v1.60 or greater.
1. Ensure you're have Jupyter Extension v2021.9 or greater installed.
1. Ensure that you're using a kernel based on Python 3.7 or greater.
1. Ensure you've restarted VS Code after verifying all of the above.

See more details in the [IPython documentation](https://ipython.readthedocs.io/en/stable/install/kernel_install.html).

If you think ipykernel is installed correctly but are still having issues, please feel free to [log a bug](https://github.com/microsoft/vscode-jupyter/issues/new?assignees=&labels=bug&template=1_bug_report.md) with further details. 
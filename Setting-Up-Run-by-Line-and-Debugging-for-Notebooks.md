The Run by Line and Debugging features for Python notebooks requires ipykernel v6.0.0 or greater to be installed in the notebook's kernel.

### Anaconda
1. Use Anaconda Navigator or an Anaconda prompt to install ipykernel into your desired notebook environment. 
1. Close and reopen VS Code and your desired notebook. The `Developer: Reload Window` command works well for this.

### Pip
1. Open a Python terminal and activate your desired notebook environment.
1. Run `pip install -U ipykernel`
1. Close and reopen VS Code and your desired notebook. The `Developer: Reload Window` command works well for this.

### Troubleshooting
<details>
<summary> Ensure that ipykernel version 6.0.0 or greater is installed in the environment you're using for your notebook. Execute the following code snippet to check:</summary>
 
code | example
-------|-------
```import ipykernel```<br>```ipykernel.__version__``` | ![image](https://user-images.githubusercontent.com/11685408/141598603-a45edb8e-b4f8-491b-871d-4b1a9623ee2e.png)
</details>

<details>
<summary> Ensure that you're using a kernel based on Python 3.7 or greater.</summary>

code | example
-------|-------
```import sys```<br>```sys.version``` | ![image](https://user-images.githubusercontent.com/11685408/141598700-c6f9f2d6-b03f-43ba-8eee-373e133aee96.png)
</details> 

<details>
<summary> Ensure you're using VS Code v1.60 or greater. </summary>

![image](https://user-images.githubusercontent.com/11685408/141598439-eafa7d2f-9b73-44a6-a910-8553037676dc.png)
</details>

<details>
<summary> Ensure you're have Jupyter Extension v2021.9 or greater installed. </summary>

![image](https://user-images.githubusercontent.com/11685408/141598244-97c8f359-2647-459d-80f3-2bf45fcbf2a7.png)
</details>


## Ensure you've restarted VS Code after verifying all of the above.

See more details in the [IPython documentation](https://ipython.readthedocs.io/en/stable/install/kernel_install.html).

If you think ipykernel is installed correctly but are still having issues, please feel free to [log a bug](https://github.com/microsoft/vscode-jupyter/issues/new?assignees=&labels=bug&template=1_bug_report.md) with further details. 
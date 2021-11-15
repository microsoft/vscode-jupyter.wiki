## Built in modules overridden by user code

Python kernels can fail to start if files such as `os.py` or `random.py` are created in the workspace folder.

Python too has built in modules such as `os` and `random`, thus when such files are placed in a directory that Python looks for modules, these get loaded instead of the built in modules. As a result the Python run time behaviour is unexpected and in most cases kernels would fail to start successfully.

Note, there are situations when users would want to overwrite such built in modules, however defining such a use case is beyond the scope of this WIKI.
When creating such files, please be mindful of how the python runtime loads modules and how it can impact running of kernels.

**Recommended solution**
Please consider renaming the module so that it doesn't conflict with built in modules, e.g. rename `random.py` to `random_.py` or `my_random.py` or other.

For more information about Python modules, please see [Modules](https://docs.python.org/3/tutorial/modules.html) and [Importing Modules](https://docs.python.org/3/library/modules.html) 

## Module not installed

Python kernels can fail to start if some modules such as `pytprocess` `ipykernel`, `pyzmq`, etc are not installed.

**Recommended solution**
* Please consider installing the missing modules.
* If they have already been installed, its possible it hasn't been installed correct, hence try the reinstall option as follows:
    * `python -m pip install <xyz> -U --fore-reinstall`
    * `conda install --name <environment name> --update-deps --force-reinstall` (if using Conda environments)


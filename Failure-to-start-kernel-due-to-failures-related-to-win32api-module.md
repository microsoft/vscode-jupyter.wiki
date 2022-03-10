Python kernels can fail to start due to errors related to the Win32api module.

### Recommended solution

* Based on the below links, installing `pywin32` using pip (`python -m pip install pywin32` or `conda install --force-reinstall pywin32`) seems to have resolved this for some.
    * https://github.com/jupyter/notebook/issues/4980
    * https://stackoverflow.com/questions/58612306/how-to-fix-importerror-dll-load-failed-while-importing-win32api

If you encounter any problems when upgrading (eg, "module not found" errors or similar), you should execute:
`python Scripts/pywin32_postinstall.py -install`
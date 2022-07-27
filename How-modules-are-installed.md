This page describes the different modules installed by the Jupyter extension and all the different ways we install them.

# Modules

The Jupyter Extension installs these different [modules](https://github.com/microsoft/vscode-jupyter/blob/b2a6d67e7a2571382b389a77c415436948bd3b64/src/kernels/installer/types.ts#L15):

| Module   |      What it's used for |
|------|-----|
|jupyter| When there's no [ZMQ](https://github.com/microsoft/vscode-jupyter/wiki/Raw-vs-Jupyter-Kernels) support, we install the 'jupyter' module|
|notebook| Jupyter is supposed to come with the `notebook` module but it can sometimes be missing it. The `notebook` module is responsible for starting a server and providing the `notebook` api|
|ipykernel| The ipykernel module is an implementation of a Jupyter kernel. It's needed to run a python based kernel|
|nbconvert| nbconvert is a cli tool for converting notebooks to and from different formats. We use this to convert to html and pdf|
|kernelspec| This isn't really a module. It's a jupyter command as in `jupyter kernelspec`. If this doesn't work, we reinstall the jupyter module|\
|pandas| Pandas is required to view [dataframes](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html) (or types that can be converter into a dataframe).|
|pip| [Pip](https://pypi.org/project/pip/) is one of the ways to install packages in Python. It is our most common method for installing|
|ensurepip| [ensurepip](https://docs.python.org/3/library/ensurepip.html) is a way to check for pip if it's not found. We check this module to see if we can use it when pip is missing. If this module isn't available, we run a get-pip script.|
This page describes the different modules installed by the Jupyter extension and all the different ways we install them.

# Modules

The Jupyter Extension installs these different [modules](https://github.com/microsoft/vscode-jupyter/blob/b2a6d67e7a2571382b389a77c415436948bd3b64/src/kernels/installer/types.ts#L15):

| Module   |      What it's used for |
|------|-----|
|notebook| When there's no [ZMQ](https://github.com/microsoft/vscode-jupyter/wiki/Raw-vs-Jupyter-Kernels) support, the jupyter `notebook` module is needed to run a server|
|ipykernel| The ipykernel module is an implementation of a Jupyter kernel. It's needed to run a python based kernel|
|nbconvert| nbconvert is a cli tool for converting notebooks to and from different formats. We use this to convert to html and pdf|
|kernelspec| This isn't really a module. It's a jupyter command as in `jupyter kernelspec`. If this doesn't work, we reinstall the jupyter module|

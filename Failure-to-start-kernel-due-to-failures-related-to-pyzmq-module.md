Python kernels can fail to start due to errors related to the [pyzmq](https://pyzmq.readthedocs.io/en/latest/) module. This module is used by the Jupyter kernel for all communications using the [ZeroMQ](https://zeromq.org/) protocol.

### Recommended solution

* Please consider installing the `pyzmq` module.
* If they have already been installed, its possible it hasn't been installed correct, hence try the reinstall option as follows:
    * `python -m pip install ipykernel pyzmq -U --force-reinstall`
    * `conda install -c anaconda ipykernel pyzmq --name <environment name> --update-deps --force-reinstall` (if using Conda environments)

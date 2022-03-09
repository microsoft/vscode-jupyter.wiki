Python kernels can fail to start if some modules such as [ptyprocess](https://pypi.org/project/ptyprocess/), [ipykernel](https://pypi.org/project/ipykernel/), [pyzmq](https://pypi.org/project/pyzmq/), etc are not installed.

### Recommended solution
* Please consider installing the missing modules.
* If they have already been installed, its possible it hasn't been installed correct, hence try the reinstall option as follows:
    * `python -m pip install <xyz> -U --force-reinstall`
    * `conda install --name <environment name> <xyz> --update-deps --force-reinstall` (if using Conda environments)


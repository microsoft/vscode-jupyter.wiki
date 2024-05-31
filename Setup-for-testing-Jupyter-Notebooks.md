There are a number of options for setting up Python to test Jupyter Notebooks.

# Option 1 - Codespace

* Create a new Codespace using the template [Jupyter Notebook](https://github.com/github/codespaces-jupyter)    

![image](https://github.com/microsoft/vscode-jupyter/assets/1948812/03295384-aace-4962-a024-79ec0839b299)

Note: 
* The Jupyter extension will only show 1 Python environment in the kernel Picker

WARNING
* When using Python extension, always remember to use the same Python env as used by Jupyter Kernel Picker

# Option 2 - Create a Virtual/Conda Environments  

Note:
Ensure you have [Python](https://www.python.org/downloads/) installed 


Here are some ways to create a virtual environment
* Select the Command `Python: Create Environment...` and follow the prompts
* Use the `Create Python Environment` from the Kernel Picker

![image](https://github.com/microsoft/vscode-jupyter/assets/1948812/3ac275c4-739a-425a-90e0-330603cae20f)

![image](https://github.com/microsoft/vscode-jupyter/assets/1948812/f372ee63-3cf1-4780-bf88-533090bcdceb)


# Option 3 - Docker Images in Jupyter Extension Repo

* Ensure you have [Remote Development[[() extension pack installed
* Open the Jupyter extension repo in VS Code
* Select the command `Dev Containers: Reopen in Container`
* From the list of container select any of the items with the pattern `test-*-python`
These are containers that open in a test folder and have Python installed and setup.
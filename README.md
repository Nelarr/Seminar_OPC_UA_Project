# Instructions
Clone the repository and change into its folder:

``` bash
git clone https://github.com/Nelarr/Seminar_OPC_UA_Project.git  
cd Seminar_OPC_UA_Project  
```
Create a virtual environment. On macOS/Linux, use `python3` if `python` isn’t recognized:
``` bash
python -m venv .venv  
```
If creating the environment fails because the `venv` module is missing, install your operating system’s Python `venv` package, then retry. For example, on Debian/Ubuntu, it’s commonly provided by a package named `python3-venv`.
# macOS/Linux
``` bash
source .venv/bin/activate  
python -m pip install -r requirements.txt  
python -m pip install jupyterlab  
jupyter lab
```
If `python` isn’t recognised after activating the environment, use `python3 -m pip` for the install commands.
# Windows PowerShell
``` powershell
.venv\Scripts\Activate.ps1  
python -m pip install -r requirements.txt  
python -m pip install jupyterlab  
jupyter lab  
```

# Run the notebook
1. Select `notebook.ipynb` in Jupyter Lab
2. Read the information and instructions for each cell before running
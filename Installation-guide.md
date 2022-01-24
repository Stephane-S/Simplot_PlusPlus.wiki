SimPlot++ is available as an executable on Windows and as a python script for Windows, Mac OS and Linux/Unix


# Windows
SimPlot++ for Windows is available either as an executable file or as a Python script.
## Executable
The Windows installer can be found in the [release](https://github.com/Stephane-S/Simplot_PlusPlus/releases/tag/v1.0). Click on the `SimPlot++-1.0-win64.msi` file to download it.

## Python script
A `requirements.txt` file containing all required libraries is available in the GitHub repository.

Assuming Python 3.8 or higher is installed on the machine, the script should be functioning well if the libraries are installed.

<u>Here is an example of how to run the script in Windows that should work (easily adaptable to Linux/Mac OS):</u>
1. Go to the folder containing `main.py` after downloading the source code.
1. create a new virtual environment (venv) in your Windows PowerShell with `python3 -m venv SimPlot++_venv `
2. Still in the PowerShell, enter the new venv with `SimPlot++_env/Scripts/Activate.ps1`
3. Install the required libraries with `pip install -r requirements.txt`
4. Launch SimPlot++ with `python3 main.py`

# Linux/UNIX and Mac OS


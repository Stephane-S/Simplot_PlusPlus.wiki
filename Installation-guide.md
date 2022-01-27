SimPlot++ for Windows is available either as an [executable file](https://github.com/Stephane-S/Simplot_PlusPlus/releases) or as a Python script.

# Windows version
SimPlot++ for Windows is available either as an executable file or as a Python script.
## Executable
The Windows installer can be found at the [release](https://github.com/Stephane-S/Simplot_PlusPlus/releases). Click on the `SimPlot++-x.x-win64.msi` file to download it.

## Python script
A `requirements.txt` file containing all required libraries is available in the GitHub repository.

Assuming Python 3.8 or higher is installed on the machine, the script should run well with the libraries installed.

<u>Here is an example of how to run the script in Windows:</u>
1. After downloading the source code, go to the folder containing `main.py`.
1. Create a new virtual environment (venv) in your Windows PowerShell using `python3 -m venv SimPlot++_venv `.
2. Still in the PowerShell, enter the new venv using `SimPlot++_env/Scripts/Activate.ps1`.
3. Install the required libraries using `pip install -r requirements.txt`.
4. Launch SimPlot++ using `python3 main.py`.

# Linux/UNIX and Mac OS versions
SimPlot++ is available as a Python script.

## Python script
A `requirements.txt` file containing all required libraries is available in the GitHub repository.

Assuming Python 3.8 or higher is installed on the machine, the script should run well with the libraries installed.

<u>Here is an example of how to run the script in Linux/UNIX and Mac OS:</u>
1. After downloading the source code, go to the folder containing `main.py`.
2. If you do not have `virtualenv` installed, run `python3 -m pip install --user virtualenv`
3. Create a new virtual environment (venv) in your terminal using `python3 -m venv SimPlot++_env`.
4. Still in the terminal, enter the new venv using `source SimPlot++_env/bin/activate`.
5. Install the required libraries using `python3 -m pip install -r requirements.txt`.
6. Launch SimPlot++ using `python3 main.py`.


# Development Software Setup

## Pre-requisites:

- Elevated PowerShell access (Administrator privileges).
- A working internet connection.

## A - Steps in Elevated PowerShell Prompt

### Install Chocolatey
Skip this step for Manual Install

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

### Install Visual Studio Code

#### Manual Install:
[VS Code download](https://code.visualstudio.com/docs/?dv=win64)

#### Chocolatey Install:
```powershell
choco install vscode --yes --params "/NoDesktopIcon /NoQuicklaunchIcon"
```

### Install git
#### Manual Install:
[git download](https://git-scm.com/download/win)

#### Chocolatey Install:
```powershell
choco install --yes git.install
```

### Install Anaconda
#### Manual Install:
[Anaconda download](https://www.anaconda.com/download)

```powershell
/S /InstallationType=JustMe /RegisterPython
/D='D:\Anaconda3'
```
#### Chocolatey Install:
```powershell
choco install --yes anaconda3 --params "/JustMe /D:'D:\Anaconda3'
```

## B - Steps in Anaconda Powershell Prompt

### Verify User Session in PowerShell

Before continuing the setup, ensure you are running the PowerShell Prompt with User privileges:

```powershell
((Get-WmiObject -Class Win32_ComputerSystem | Select-Object -ExpandProperty UserName) -eq "$env:USERDOMAIN\$env:USERNAME")
```

(should return: `True`)

### Install Visual Studio Code Extensions

```powershell
code --install-extension ms-python.python
```

```powershell
code --install-extension yzhang.markdown-all-in-one
```

### Clone Qcodes Repositories

```powershell
git clone --recurse-submodules https://github.com/Geowissenschaften/Qcodes.git D:\Qcodes
Set-Location D:\Qcodes
git remote add upstream https://github.com/QCoDeS/Qcodes.git
git fetch --tags upstream
```

```powershell
git clone --recurse-submodules https://github.com/Geowissenschaften/Qcodes_contrib_drivers.git D:\Qcodes_contrib_drivers
Set-Location D:\Qcodes_contrib_drivers
git remote add upstream https://github.com/QCoDeS/Qcodes_contrib_drivers.git
git fetch --tags upstream
```

### Setting up Qcodes Development Environment

```powershell
conda update --yes -n base -c defaults conda
conda create --yes --name qcodes
conda activate qcodes
conda install --yes pip git pytest

pip install --editable D:\Qcodes\[test] --requirement D:\Qcodes\requirements.txt

pip install --editable D:\Qcodes_contrib_drivers
```

### Run Qcodes Tests

Navigate to the Qcodes directory and execute tests:

```powershell
Set-Location D:\Qcodes
pytest --cov=qcodes --cov-report xml --cov-config=pyproject.toml
```

### Add Jupyter Support

```powershell
conda install -c anaconda ipykernel
python -m ipykernel install --user --name=qcodes
```

### Clone DAC-HISS Repositorys

```powershell
git clone https://github.com/Geowissenschaften/DAC-HISS.git D:\DAC-HISS
git clone https://github.com/Geowissenschaften/DAC-HISS.wiki.git D:\DAC-HISS.wiki
```


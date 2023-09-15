# Development Software Setup

## Pre-requisites:

- Elevated PowerShell access (Administrator privileges).
- A working internet connection.

## A - Steps in Elevated PowerShell Session

### Verify Elevated PowerShell Session

Before starting the setup, ensure you are running the PowerShell session with Administrator privileges:

```powershell
(New-Object Security.Principal.WindowsPrincipal([Security.Principal.WindowsIdentity]::GetCurrent())).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

(should return: `True`)

### Install Chocolatey

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

### Install git:

```powershell
choco install --yes git.install
```

### Install Visual Studio Code:

```powershell
choco install vscode --yes --params "/NoDesktopIcon /NoQuicklaunchIcon"
```

## B - Steps in User PowerShell Session

### Verify User Session in PowerShell

Before continuing the setup, ensure you are running the PowerShell session with User privileges:

```powershell
((Get-WmiObject -Class Win32_ComputerSystem | Select-Object -ExpandProperty UserName) -eq "$env:USERDOMAIN\$env:USERNAME")
```

(should return: `True`)

### Install Visual Studio Code Extensions

```powershell
code --install-extension ms-python.python
code --install-extension yzhang.markdown-all-in-one
```

### Install Anaconda

```powershell
choco install --yes anaconda3 --params "/JustMe /AddToPath /D='D:\anaconda3'"
```

### Clone Qcodes Repositorys

```powershell
git clone https://github.com/Geowissenschaften/Qcodes.git D:\Qcodes
git clone https://github.com/Geowissenschaften/Qcodes_contrib_drivers.git D:\Qcodes_contrib_drivers
```

### Setting up Qcodes Development Environment

```powershell
conda create --name qcodes_dev
conda activate qcodes_dev
conda install --yes pip git pytest

& "D:\anaconda3\envs\qcodes_dev\Scripts\pip" install --requirement D:\Qcodes\requirements.txt
& "D:\anaconda3\envs\qcodes_dev\Scripts\pip" install --editable D:\Qcodes

& "D:\anaconda3\envs\qcodes_dev\Scripts\pip" install --editable C:\pCloud\DCEM\qcodes\Qcodes_contrib_drivers_dev

```

```

```

### Run Qcodes Tests

Navigate to the Qcodes directory and execute tests:

```powershell
Set-Location D:\Qcodes
pytest --cov=qcodes --cov-report xml --cov-config=setup.cfg
```

### Add Jupyter Support

```powershell
conda install -c anaconda ipykernel
python -m ipykernel install --user --name=qcodes
```


# Installation Guide

Welcome to the installation guide for the DEM Roughness Calculator. This page will walk you through the steps required to install and set up the software on your system. The DEM Roughness Calculator supports Windows, macOS, and Linux operating systems.

## Prerequisites

Before installing the DEM Roughness Calculator, ensure you meet the following requirements:

- **Python**: You need Python version 3.12 or higher installed on your computer. You can download Python from the [official Python website](https://www.python.org/downloads/). On Windows systems: Ensure to check the box that says "Add Python 3.12 to PATH" at the beginning of the installation process.
- **pip**: Ensure that pip (Python's package installer) is installed with Python. This usually comes by default with Python installations, but you can verify by running `pip --version` in your command line or terminal.

## Step-by-Step Installation

### 1. Open Your Command Line Interface
- **Windows**: Open Command Prompt or PowerShell.
- **macOS**: Open Terminal.
- **Linux**: Open your preferred terminal emulator.

### 2. Install the Package
Run the following command in your command line interface:
```bash
pip install dem-roughness-calculator
```
This command downloads and installs the DEM Roughness Calculator along with its dependencies. If you encounter any permission issues, try adding `sudo` before the command on macOS or Linux, or run the Command Prompt as Administrator on Windows.

### 3. Verify Installation
To ensure the DEM Roughness Calculator was installed correctly, you can check the installation by running:
```bash
demgui
```
That should start the GUI version of the program

## Running the Software

- **GUI Version**: To start the graphical user interface, simply run:
  ```bash
  demgui
  ```
  This command launches the GUI where you can interactively load DEM files, set parameters, and view the roughness calculations.

- **CLI Version**: For the command-line interface, use:
  ```bash
  demcli
  ```
  You can add additional arguments as needed for automated processing. See the [CLI Usage Guide](#) for more details.

## Updating the Software
To update the DEM Roughness Calculator to the latest version when released, use:
```bash
pip install --upgrade dem-roughness-calculator
```

## Uninstalling the Software
If you need to uninstall the DEM Roughness Calculator, execute:
```bash
pip uninstall dem-roughness-calculator
```

## Troubleshooting
If you run into any issues during the installation or running of the DEM Roughness Calculator, please refer to the [Troubleshooting](#) section of the wiki. If your issue is not listed there, do not hesitate to contact support or submit an issue on the GitHub repository.
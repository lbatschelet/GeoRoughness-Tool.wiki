# Installation Guide

Welcome to the installation guide for the DEM Roughness Calculator. This page will walk you through the steps required to install and set up the software on your system. The DEM Roughness Calculator supports Windows, macOS, and Linux operating systems.

## Installation Guide for DEM Roughness Calculator

This guide provides detailed steps for installing the DEM Roughness Calculator on Windows, macOS, and Linux systems. Please follow the instructions specific to your operating system.

### Prerequisites

Before you begin, ensure that your system meets the following requirements:
- **Python 3.12 or later**: The software is built to run with Python 3.12 and above.
- **pip**: Python's package installer, used to install the DEM Roughness Calculator.

### Step-by-Step Installation

<details>
<summary>Windows</summary>

#### Windows

1. **Install Python**:
   - Visit the [official Python website](https://www.python.org/downloads/).
   - Download the installer for Python 3.12 or later.
   - Run the installer. Ensure to check the box that says "Add Python 3.12 to PATH" at the beginning of the installation process.
   - Complete the installation.

2. **Verify Installation**:
   - Open Command Prompt and type:
     ```
     python --version
     ```
     This should display the Python version installed.
   - Check pip is installed:
     ```
     pip --version
     ```

3. **Install DEM Roughness Calculator**:
   - In the Command Prompt, run:
     ```
     pip install dem-roughness-calculator
     ```
     This command downloads and installs the DEM Roughness Calculator along with its dependencies. If you encounter any permission issues, try  running the Command Prompt as Administrator on Windows.

</details>

<details>
<summary>macOS</summary>

#### macOS

1. **Install Python**:
   - You can install Python using Homebrew (a package manager for macOS). If you do not have Homebrew installed, you can install it by pasting the following command in a Terminal window:
     ```
     /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
     ```
   - Once Homebrew is installed, install Python by running:
     ```
     brew install python@3.12
     ```

2. **Verify Installation**:
   - In the Terminal, run:
     ```
     python3 --version
     ```
     - This should return the version of Python installed.
   - Ensure pip is working:
     ```
     pip3 --version
     ```

3. **Install DEM Roughness Calculator**:
   - In the Terminal, run:
     ```
     pip3 install dem-roughness-calculator
     ```
     This command downloads and installs the DEM Roughness Calculator along with its dependencies. If you encounter any permission issues, try adding `sudo` before the command.
</details>

<details>
<summary>Linux</summary>

#### Linux

1. **Install Python**:
   - Most Linux distributions come with Python pre-installed. If not, you can install it using your distribution’s package manager. For Ubuntu, use:
     ```
     sudo apt update
     sudo apt install python3.12 python3-pip
     ```

2. **Verify Installation**:
   - Check Python installation:
     ```
     python3 --version
     ```
   - Check pip installation:
     ```
     pip3 --version
     ```

3. **Install DEM Roughness Calculator**:
   - Use pip to install:
     ```
     pip3 install dem-roughness-calculator
     ```
     This command downloads and installs the DEM Roughness Calculator along with its dependencies. If you encounter any permission issues, try adding `sudo` before the command.
</details>

## Running the Software

### Graphical User Interface (GUI) Version

To start the graphical user interface, simply run:
  ```bash
  demgui
  ```
  This command launches the GUI where you can interactively load DEM files, set parameters, and view the roughness calculations.

### CLI Application

For those who prefer working in a command-line environment, the CLI provides a robust solution. Here’s how to use it:

```bash
demcli --input_path "path/to/input.tif" --output_dir "path/to/output" --window_size 1.0 --band_number 1 --high_value_threshold 1.0 --category_thresholds 0.1, 0.2, 0.3
```
Only the input and output paths must be declared. All other parameters are optional and set to default values if omitted.

## First Calculation

To perform your first roughness calculation:

1. Prepare a GeoTIFF file - Ensure you have a GeoTIFF file ready for processing.
2. Choose your parameters - Depending on your mode (GUI or CLI), set the necessary parameters such as window size, band number, high value threshold, and categorical thresholds.
3. Run the analysis - Execute the analysis to calculate the roughness. In GUI mode, follow the prompts in the interface. In CLI mode, include the parameters in your command.

## Next Steps

- Viewing Results: Learn how to view and interpret the output from your roughness calculations.
- Advanced Features: Explore more advanced features of the DEM Roughness Calculator, such as adjusting thresholds and using different band numbers for analysis.


## Updating the Software
To update the DEM Roughness Calculator to the latest version when released, use:
```bash
pip3 install --upgrade dem-roughness-calculator
```

## Uninstalling the Software
If you need to uninstall the DEM Roughness Calculator, execute:
```bash
pip3 uninstall dem-roughness-calculator
```

## Troubleshooting
If you run into any issues during the installation or running of the DEM Roughness Calculator, please refer to the [Troubleshooting](#) section of the wiki. If your issue is not listed there, do not hesitate to contact support or submit an issue on the GitHub repository.
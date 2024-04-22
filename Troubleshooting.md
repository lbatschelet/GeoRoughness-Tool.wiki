# Troubleshooting

Welcome to the troubleshooting page for the DEM Roughness Calculator. Here, you'll find common issues that users might encounter while installing or using the software, along with steps to resolve them. If your problem is not listed here, please consider reaching out via the [GitHub issues page](https://github.com/lbatschelet/dem-roughness-calculator/issues) for further assistance.

## Installation Issues

### Python or pip Not Found

**Symptoms:**
- Receiving errors like "Python is not recognized as an internal or external command" or "pip is not recognized as an internal or external command".

**Solution:**
- Ensure that Python and pip are correctly installed and that their respective executable paths are added to your system's PATH environment variable. Reinstall Python from the [official website](https://www.python.org/downloads/), making sure to check the option "Add Python to PATH" during installation.

### Permission Errors During Installation

**Symptoms:**
- Errors that include permissions issues, such as "Permission denied" when trying to install the package using pip.

**Solution:**
- Try running the install command with elevated privileges:
  - On Windows, open Command Prompt as Administrator and run:
    ```bash
    pip install dem-roughness-calculator
    ```
  - On macOS or Linux, prepend the command with `sudo`:
    ```bash
    sudo pip install dem-roughness-calculator
    ```

## Runtime Issues

### "ImportError" or "Module Not Found"

**Symptoms:**
- Errors when trying to launch the GUI or CLI that include messages like "No module named 'roughness_calculator'" or specific messages about failing to import a module.

**Solution:**
- Ensure that the package was installed in the Python environment you are currently using. Sometimes, multiple Python installations can lead to confusion about where the package was installed.
- Check your Python environment and make sure that the command line or terminal is using the Python version where the package was installed.

### GUI Does Not Start

**Symptoms:**
- Running `demgui` does nothing, or errors out without opening a window.

**Solution:**
- Make sure that all dependencies, especially those related to graphical interface elements (like Tkinter), are correctly installed. Tkinter should come with standard Python installations, but it might be missing in some minimal or custom Python environments.

### Errors with File Paths

**Symptoms:**
- Errors that occur when you try to load a file or save output, typically stating that the file or directory does not exist.

**Solution:**
- Check the file paths you are entering for accuracy. Make sure that all directory paths and file names are correct and that they adhere to your operating system's path formatting rules.
- Ensure that the application has read and write permissions for the directories where files are being loaded or saved.

## Display Issues

### Preview Not Displaying Correctly

**Symptoms:**
- The preview of the processed DEM is not displayed, appears corrupted, or does not reflect the changes expected after processing.

**Solution:**
- Check if the roughness calculations are being correctly applied and that the output values fall within the visible range for the pseudo-colored preview.
- Ensure that your display or graphics settings are configured to correctly show high-resolution images.

## Further Assistance

If the steps listed here do not resolve your issues, or if you encounter a different problem, please document the issue with as much detail as possible and post it on our [GitHub issues page](https://github.com/lbatschelet/dem-roughness-calculator/issues). Include error messages, screenshots, and steps leading up to the issue to help us resolve it more quickly.
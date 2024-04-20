This is a guide to get the GUI Version of the program going. For a more detailed look at the CLI Verison, [visit the wiki.](https://github.com/lbatschelet/dem-roughness-calculator/wiki/GeoTIFF-Surface-Roughness-Calculator-CLI).


## Setup

### 1. Install python

Install `python 3.8` or higher.
You can download it from the [official website](https://www.python.org/downloads/).

### 2. Make sure pip is installed

Check that `pip` is installed. It is a package installer for Python that is usually installed as part of the Python installation. You can check it by running the following command in your terminal

```bash
pip --version
```

If it is not installed, you can install it by following the instructions on the [official website](https://pip.pypa.io/en/stable/installation/).

### 3. Install git

Check that `git` is installed. It is a version control system. You can check it by running the following command in your terminal

```bash
git --version
```

If it is not installed, you can install it by following the instructions on the [official website](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

### 4. Set working directory

Select a directory where you want to clone the repository. You can do that by running the following command in your terminal:

```bash
cd /path/to/your/directory
```

### 5. Clone the repository

Clone the repository to your local machine. You can do that by running the following command in your terminal:

```bash
git clone https://github.com/lbatschelet/dem-roughness-calculator.git
```

### 6. Install libraries

Install the required libraries by running the following command in your terminal:

```bash
pip install -r requirements.txt
```

### 7. Rund the script!

Run the script by running the following command in your terminal:

```bash
python3 ./roughness_calculator/dem_roughness_calculator.py
```
## Description
This tool allows for the processing of GeoTIFF files to calculate surface roughness. It provides various configuration options via the command line.

## Prerequisites
Ensure that Python and all required dependencies are installed. You will need Python 3.x.

## Installation
Execute the following command to install necessary libraries:

```bash
pip install rasterio numpy pillow matplotlib
```

## Usage
To use the tool, navigate to the tool's directory in the terminal and execute the following command:

```bash
python cli_main.py <input_path> <output_dir> [options]
```

### Arguments
- `input_path`: Path to the input GeoTIFF file.
- `output_dir`: Directory where the results will be saved.

### Optional Arguments
- `--window_size`: The side length of the square window in meters (default is 1.0).
- `--band_number`: Band number to process (default is 1).
- `--high_value_threshold`: Threshold for high values to be filtered out (default is 1.0).
- `--categorical_thresholds`: List of thresholds for data categorization. Multiple values can be separated by spaces (e.g., `0.01 0.02 0.03`).

### Examples
Here is an example command showing how to run the tool with all options:

```bash
python cli_main.py "/path/to/input.tif" "/path/to/output" --window_size 1.5 --band_number 2 --high_value_threshold 0.05 --categorical_thresholds 0.01 0.016 0.02 0.03 0.04
```

This will process the GeoTIFF file at `/path/to/input.tif`, save the results in the directory `/path/to/output`, and use the specified options for window size, band number, high-value threshold, and categorical thresholds.

#### Example without categorical thresholds:
If you want to run the tool without categorizing the data based on thresholds, you can omit the `--categorical_thresholds` option:

```bash
python cli_main.py "/path/to/input.tif" "/path/to/output" --window_size 2 --band_number 1 --high_value_threshold 0.02
```

This command will process the GeoTIFF file using a window size of 2 meters, band number 1, and a high value threshold of 0.02, without applying any categorical thresholds.

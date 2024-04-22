# Parameter Explanation

This page provides detailed explanations of the parameters used in the DEM Roughness Calculator. Understanding these parameters is crucial for correctly setting up the calculations and interpreting the results.

## Input TIFF Path
- **Description**: Specifies the file path to the input GeoTIFF file that contains the DEM data.
- **Usage**: Directly affects which DEM file is processed for roughness calculation.

## Output Directory
- **Description**: The directory where the processed GeoTIFF files will be saved if specified.
- **Usage**: Optional. If not specified, the user will have the option to save the processed file after previewing the results in the GUI.

## Window Size (meters)
- **Description**: Sets the square cell size of the grid within which the roughness is calculated.
- **Default Value**: 1.0 meter.
- **Usage**: Affects the scale of the analysis; larger windows encompass more variability and may result in higher roughness values. Suitable window size depends on the scale and resolution of the DEM and the geographical context.

## Band Number
- **Description**: The specific band of the GeoTIFF to be processed. Most DEMs are single-band, but multi-band files require specification.
- **Default Value**: 1 (first band).
- **Usage**: Necessary for processing the correct band in multi-band DEMs.

## High Value Threshold
- **Description**: Sets a threshold for filtering out anomalously high values which are often considered as noise.
- **Default Value**: 1.0.
- **Usage**: Essential for maintaining data integrity by eliminating errors or outliers that can skew roughness calculations. Adjusting this value may be necessary based on the terrain and the noise characteristics of the DEM.

## Categorical Thresholds
- **Description**: Comma-separated values that define thresholds for categorizing the roughness into discrete levels.
- **Usage**: Allows for the classification of roughness into categories such as 'low', 'medium', 'high', which can be useful for visualization and further analysis. The specific thresholds should be chosen based on the distribution of roughness values and the analytical needs.

## Additional Notes
- All parameters should be chosen based on the specific requirements and context of the analysis.
- Improper configuration of parameters can lead to misleading results, hence understanding the geographical and data-specific nuances is crucial.

For more details on how these parameters interact and affect the roughness calculation, refer to the [Roughness Calculation Explained](https://github.com/lbatschelet/dem-roughness-calculator/wiki/Roughness-Calculation-Explained) page.

# Parameter Explanation

This page provides detailed explanations of the parameters used in the DEM Roughness Calculator. Understanding these parameters is crucial for correctly setting up the calculations and interpreting the results.


## Window Size (meters)
**Description**:  
Defines the size of the square grid cell used for calculating roughness. This impacts the scale of the analysis, with larger windows capturing more terrain variation.

**Default Value**:  
`1.0 meter`

**Usage**:  
Adjust based on the scale and resolution of your DEM. Larger windows are suitable for broader analyses, while smaller windows provide detailed roughness variations.

**Example**:  
- Use `0.5` to get a real world resolution of 0.5 meter of the output pixel
- Use `200` to get a real world resolution of 200 meter of the output pixel

---

## Categorical Thresholds
**Description**:  
Comma-separated values defining thresholds for categorizing roughness into discrete levels. Note the creation of a category `0` below the lowest threshold.

**Usage**:  
Creates numbered categories separated by the specified thresholds.

**Example**:  
To categorize roughness into four categories:
- Set thresholds to `"0.01, 0.2, 0.35"`
  - **Category 0**: Values below `0.01`
  - **Category 1**: Values between `0.01` and `0.2`
  - **Category 2**: Values between `0.2` and `0.035`
  - **Category 3**: Values above `0.035`

---

## Band Number
**Description**:  
Specifies the band of a multi-band GeoTIFF to process. Most DEMs are single-band, but multi-band files require specifying the band.

**Default Value**:  
`1 (first band)`

**Usage**:  
Crucial for multi-band DEMs to ensure the correct band is processed.

**Example**:  
- **Single-band DEM**: Default to `1`
- **Multi-band DEM with slope in second band**: Set to `2`

---

## High Value Threshold
**Description**:  
Sets a threshold to filter out anomalously high values, often considered noise. This helps maintain data integrity by excluding outliers.

**Default Value**:  
`10.0`

**Usage**:  
Useful when DEMs contain noise or artifacts. Adjust based on terrain characteristics and data quality.

**Example**:  
Filter high-value anomalies with a threshold of `50.0` to remove extreme border values.

---

For more details on how these parameters interact and affect the roughness calculation, refer to the [Roughness Calculation Explained](#) page.

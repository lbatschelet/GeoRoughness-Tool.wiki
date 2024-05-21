This page provides a detailed explanation of the mathematical principles used in the GeoRoughness Tool to determine the roughness of a Digital Elevation Model (DEM) and the optimization of categorization thresholds. Understanding these principles is crucial for interpreting the results accurately and making informed decisions based on the roughness metrics.

Jump to:

- [Roughness Calculation](#Roughness-Calculation)
- [Threshold Quality Calculation](#Quality-Calculation)
- [Threshold Optimization](#Threshold-Optimization)

## Roughness Calculation

### Definition of Roughness

In the context of DEMs, "roughness" typically refers to the variability or irregularity of elevation values within a specified area. It quantifies how much the terrain elevation varies within a window, which can be crucial for various applications including geomorphological studies, habitat modeling, and landscape assessment.

### Mathematical Formulation

The roughness is calculated using the standard deviation of the heights within a given window. The standard deviation is a measure of the amount of variation or dispersion of a set of values.

#### Standard Deviation

The standard deviation ($\sigma$) is calculated as the square root of the variance. The variance ($\sigma^2$) is the average of the squared differences from the Mean ($\mu$). Mathematically, it is represented as:

$$\sigma = \sqrt{\frac{1}{N} \sum_{i=1}^N (x_i - \mu)^2}$$

Where:
- $N$ is the number of elevation points within the window.
- $x_i$ represents each elevation value.
- $\mu$ is the mean elevation of all points in the window.

#### Application to GeoRoughness Tool

For each window of the specified size, the calculator:
1. Extracts the elevation values within the window.
2. Computes the mean elevation.
3. Applies the standard deviation formula to these values to determine the roughness.

### Effect of Window Size

The size of the window (`window_size`) directly influences the roughness calculation:
- **Smaller windows** might highlight local variations more prominently but may also be more sensitive to noise.
- **Larger windows** smooth out local variations and provide a broader view of elevation changes.

### Parameters Impacting Roughness Calculation

Several additional parameters can be set in the DEM Roughness Calculator to refine the roughness calculation:

#### Categorical Thresholds

These thresholds allow users to categorize the roughness into different classes (e.g., `0`, `1`, `2`) based on the calculated standard deviation. It is useful for visualizing and interpreting surface roughness across large areas.

#### Window Size

The Window Size parameter is used to determine the calculation window. It is determined using real world squares in meters. All individual elevation values in one window are then used for the roughness calculation

#### High Value Threshold

Standard deviation values that exceed this threshold are considered anomalies or noise and are excluded from the roughness calculation. This is particularly useful in urban areas or other environments with steep elevation changes that might skew the standard deviation data.

### Practical Considerations

When using the DEM Roughness Calculator, consider the following:
- Ensure the DEM is of high quality and the elevation values are accurate.
- Adjust the window size according to the scale of the features of interest.
- Interpret the results in the context of the specific landscape and project goals.

---

## Quality and Threshold Calculation Explained

This section provides a comprehensive explanation of the algorithms and mathematical principles behind the quality assessment and threshold optimization in our software. Understanding these principles is vital for interpreting the results accurately and making informed decisions based on these metrics.

### Quality Calculation

The `calculate_quality` function evaluates the accuracy of categorization performed by automated systems against a manually categorized dataset. This function is essential for verifying the reliability of automated data processing methods.

#### Algorithm Overview

1. **Data Validation and Filtering**: The method begins by ensuring that the input data arrays are not empty and do not contain designated `NO_DATA_VALUE` values, which indicate missing or irrelevant data.

2. **Categorization of Calculated Data**: Raw calculated data values are categorized into discrete classes defined by the provided `thresholds`. This categorization uses the `np.digitize` function, which assigns each data point to a category based on these thresholds.

3. **Quality Scoring**: The method calculates the discrepancy between each pair of manual and calculated categorical values. The score for each pair is determined using an exponential decay function based on the absolute difference, emphasizing larger errors more heavily.

#### Mathematical Formulation

The quality score is computed as:

$$ \text{score} = e^{-\text{difference}} $$

Where:
- **difference** = Absolute difference between manual and calculated categories.

#### Practical Considerations

- Ensure input data arrays are properly preprocessed to remove `NO_DATA_VALUE`.
- Choose appropriate thresholds that reflect meaningful categorizations relevant to your analysis.

### Threshold Optimization

The `calculate_optimized_thresholds` method computes thresholds that are used to categorize raw data values into meaningful categories.

#### Algorithm Overview

1. **Initial Data Setup**: Validates and filters out `NO_DATA_VALUE` from the data, ensuring only relevant data points are processed.

2. **Category Value Collection**: Aggregates data points into their respective categories based on the manual categorizations provided.

3. **Threshold Calculation**: Uses statistical percentiles (95th for the current category and 5th for the next category) to define thresholds that best separate these categories.

4. **Interpolation for Missing Data**: Applies interpolation to estimate thresholds for categories missing data, using adjacent known thresholds to ensure continuity.

#### Mathematical Formulation

Thresholds are determined using the formula:

$$ \text{threshold}_{i} = \frac{\text{95th percentile of category } i + \text{5th percentile of category } (i+1)}{2} $$

#### Practical Considerations

- The number of categories (`number_of_categories`) must be correctly specified to match the diversity of the data.
- Handle data with missing categories carefully to ensure thresholds are calculated consistently.

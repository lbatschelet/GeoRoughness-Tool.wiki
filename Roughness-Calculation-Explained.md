# Roughness Calculation Explained

This page provides a detailed explanation of the mathematical principles used in the DEM Roughness Calculator to determine the roughness of a Digital Elevation Model (DEM). Understanding these principles is crucial for interpreting the results accurately and making informed decisions based on the roughness metrics.

## Definition of Roughness

In the context of DEMs, "roughness" typically refers to the variability or irregularity of elevation values within a specified area. It quantifies how much the terrain elevation varies within a window, which can be crucial for various applications including geomorphological studies, habitat modeling, and landscape assessment.

## Mathematical Formulation

The roughness is calculated using the standard deviation of the heights within a given window. The standard deviation is a measure of the amount of variation or dispersion of a set of values.

### Standard Deviation Formula

The standard deviation ($\sigma$) is calculated as the square root of the variance. The variance ($\sigma^2$) is the average of the squared differences from the Mean ($\mu$). Mathematically, it is represented as:

$$\sigma = \sqrt{\frac{1}{N} \sum_{i=1}^N (x_i - \mu)^2}$$

Where:
- $N$ is the number of elevation points within the window.
- $x_i$ represents each elevation value.
- $\mu$ is the mean elevation of all points in the window.

### Application to DEM

For each window of the specified size, the calculator:
1. Extracts the elevation values within the window.
2. Computes the mean elevation.
3. Applies the standard deviation formula to these values to determine the roughness.

### Effect of Window Size

The size of the window (`window_size`) directly influences the roughness calculation:
- **Smaller windows** might highlight local variations more prominently but may also be more sensitive to noise.
- **Larger windows** smooth out local variations and provide a broader view of elevation changes.

## Parameters Impacting Roughness Calculation

Several additional parameters can be set in the DEM Roughness Calculator to refine the roughness calculation:

### High Value Threshold

Elevation values that exceed this threshold are considered anomalies or noise and are excluded from the roughness calculation. This is particularly useful in urban areas or other environments where non-natural high structures might skew the elevation data.

### Categorical Thresholds

These thresholds allow users to categorize the roughness into different classes (e.g., low, medium, high) based on the calculated standard deviation. It is useful for visualizing and interpreting the roughness across large areas.

## Practical Considerations

When using the DEM Roughness Calculator, consider the following:
- Ensure the DEM is of high quality and the elevation values are accurate.
- Adjust the window size according to the scale of the features of interest.
- Interpret the results in the context of the specific landscape and project goals.
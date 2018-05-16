The **Center Profiles** data processing option will center measured IEC X, Y, or diagonal profiles on their respective axes, according to the following algorithms.

| Method | Description |
|--------|-------------|
| None | No adjustment is applied. |
| Manual | A UI box will appear prompting you to enter shifts in the X and Y direction in mm. These shifts are then **added** to the respective IEC X and Y positions of all measured data points. |
| FWHM | The profile is shifted such that the Full Width at 50% (Half) Maximum (FWHM) defined center is zero. See [below](Profile-Centering#FWXM-Calculation) for details on this algorithm. |
| FWQM | The profile is shifted such that the Full Width at 25% (Quarter) Maximum (FWQM) defined center is zero. See [below](Profile-Centering#FWXM-Calculation) for details on this algorithm. |
| FWXM | A UI box will appear prompting to enter a fractional value (less than one) or percentage (greater than 1), then center based on the Full Width at the user-provided (X) percentage of Maximum (FWXM) defined center. See [below](Profile-Centering#FWXM-Calculation) for details on this algorithm. |
| Integral Area | The profile is centered on the data point corresponding to half of the cumulative sum of all data points using MATLAB's `cumsum() function`. No interpolation is performed between data points, so the accuracy of this method is limited to the data point spacing. |

## FWXM Calculation

Several profile centering methods and penumbra statistics compute the "width" of the profile according to some percentage of the maximum value (50% or FWHM, 25% or FWQM, etc.). The `FWXM()` private function is used to compute this value, according to the following algorithm. Note that although the profile is not required to be symmetric, errors can occur in the algorithm if noise or other obscurities are present such that there are more than two positions where the profile crosses the provided threshold (50%, 25%, etc.). 

1. First, the index of the data point with the maximum signal is identified. Data points with indices below this index are referred to as the "lower" side of the profile, while larger indices are referred to as the "upper" side. 

1. Next, the index of the lower data point just below the provided threshold (50%, 25%, etc.) is identified using the `find()` function.

1. The four data points immediately surrounding the lower index are linearly interpolated to find the exact position at the threshold. This is the lower threshold position.

1. The same steps are performed on the upper side of the profile to find the upper threshold position.

1. The width is the difference between the upper and lower thresholds, while the center is the mean.
<br><br>
[[fwhm_example.png]]

## Reference Centering

If the [[Configuration Options]] variable `CENTER_REFERENCE` is set to 1, the IEC X and Y reference profile(s) will also be centered. This centering occurs after the reference profiles are extracted for each measured profile, and the same algorithm is used. Generally this is not necessary; however, there may be instances when evaluating asymmetric profiles, for example, where this setting can be used to remove any positioning issues.
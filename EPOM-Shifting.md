The **Shift by EPOM** data processing feature will adjust the profile depth (IEC Z) relative to the reference data, and can be used with cylindrical chambers to account for the Effective Point of Measurement (EPOM). The following methods are currently available. Note, if an electron beam energy is selected along with 0.5 rcav, then changed to a photon beam energy, the application will automatically update the EPOM shift to 0.6 rcav, and vice versa [(Almond, 1999)](https://doi.org/10.1118/1.598691).

| Method | Description |
|--------|-------------|
| None | No shift is applied to the profile data |
| Manual | The UI will prompt to enter a shift. Positive values will shift the depth of each data point in the positive IEC Z direction (upstream, or shallower depth) direction. |
| 0.6&nbsp;rcav | The profile data points will be shifted upstream by 60% of the selected detector's radius (defined in the detector config file, see [[Detector List]] for details). Used for photon beams. |
| 0.5&nbsp;rcav | The profile data points will be shifted upstream by 50% of the selected detector's radius (defined in the detector config file, see [[Detector List]] for details). Used for electron beams. |
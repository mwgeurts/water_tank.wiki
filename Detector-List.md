The [[Configuration Options]] `DETECTOR_FILE` setting specifies the location of the [detector file](https://github.com/mwgeurts/water_tank/blob/master/detectors.txt) to be parsed when the Water Tank TPS Comparison application is loaded. This file contains a list of detector names and cavity diameters (in mm), separated by an equals (=) sign, that are listed under the **Detector Model** dropdown selection menu. White space before or after the detector name is stripped. The detector model is used in the following ways throughout the application.

* [[EPOM Shifting]] If the 0.5*R<sub>cav</sub> or 0.6*R<sub>cav</sub> option is selected, the detector cavity radius will be used to shift the profile to account for the Effective Point Of Measurement (EPOM).
* [[PDI to PDD Conversion]] If electron profiles are loaded and AAPM TG-21 or TG-51 PDI to PDD conversion is selected, the detector cavity radius is used to compute the chamber replacement factor P<sub>repl</sub> using Table V from AAPM Reprot 32 [(Kahn, 1991)](http://dx.doi.org/10.1118/1.596695).
* [[Detector Convolution]] 



If the `ASK_RCAV` boolean [[Configuration Options]] setting is set to 1, the user is prompted to enter a cavity radius each time a profile is loaded.
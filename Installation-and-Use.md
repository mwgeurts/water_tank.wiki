The following page provides information regarding installation and basic use of the Water Tank TPS comparison tool. For detail on more advanced features, select an option under the Extra Features section of the side bar.

## Contents

* [Installation](#installation)
   * [Git-based installation](#git-based-installation)
   * [App-based installation](#app-based-installation)
   * [Compiled installation](#compiled-installation)
* [Getting Started](#getting-started)
   * [Load Water Tank Profiles](#load-water-tank-profiles)
   * [SNC IC Profiler Buildup](#snc-ic-profiler-buildup)
   * [Data Processing, Review, and Export](#data-processing-review-and-export)

## Installation

There are three common methods for installation: git-based, app-based, and compiled. The first two require the user to have MATLAB installed with the Image Processing and Curve Fitting toolboxes (Curve Fitting is only needed if applying [[Profile Smoothing]] or using the [[Output Factor Analysis]] or [[PDD Modeling]] tools). For a full list of operating system and software pre-requisites, see [[Software Compatibility]].

### Git-based installation

This installation modality is best suited for people looking to customize this application. From a git-enabled terminal, navigate to the directory you intend to download this application into and then enter the command `git clone --recursive https://github.com/mwgeurts/water_tank`. The `--recursive` flag is important as this application uses submodules to pull code from other projects. Once downloaded, you can edit the `config.txt` as you choose (note, if you want to prevent future syncs from overwriting the config.txt file, simply add it to your `.gitignore` list. 

Alternatively, if you plan to add new features to the tool, you can fork this application (and submodules) to your own account, clone it locally, navigate inside the repository, then add this project as an upstream source using the command `git remote add upstream https://github.com/mwgeurts/water_tank.git`. If you'd like to contribute your improvements to this project, file a pull request.

### App-based installation

This tool can be installed as a MATLAB App by downloading and executing the file [WaterTankAnalysisTool.mlappinstall](https://github.com/mwgeurts/water_tank/blob/master/WaterTankAnalysisTool.mlappinstall) from this repository. MATLAB will prompt you to install an app (or update your existing App if previously downloaded), then add an icon to the Apps tab. Note, if you edit the `config.txt` file, updating the App will overwrite it each time, requiring you to go back and re-customize it.

The MATLAB App installer will be updated for all stable releases as well as works-in-progress that have been reasonably tested. If you notice that the App is not up to date with the latest master version, contact the author.

### Compiled installation

For users that do not have MATLAB, contact the author to request a compiled version of this application. Compiled versions can generally be created for Windows 64-bit and Mac. The MATLAB Component Runtime (MCR) will not be compiled with the tool and must be downloaded from https://www.mathworks.com/products/compiler/matlab-runtime.html. The MCR version will generally be within the last one or two releases.

## Getting Started

Following installation, execute the application through its main function `WaterTankAnalysis`. The tool will automatically change to the working directory and initialize the application interface. It is during initialization that the [[Configuration Options]] are read in from the `config.txt` file, the [[Detector List]] is parsed from `detectors.txt`, and the [[Reference Data]] are loaded. 

### Load Water Tank Profiles

To open a profile, select the **Profile Format** from the dropdown menu under Input Data (shown below) and then click **Browse**. See [[Software Compatibility]] for a list of supported file formats. A file selection modal dialog box will appear allowing you to select which files to load. Note, multiple files can be selected and loaded at once. By default, the dialog box will filter out all files that do not match the file extension(s).

[[input_data.png]]

After clicking **OK**, the dialog box will disappear and the application will attempt to parse the selected files. If the file format supports multiple files, a second dialog box will appear listing all profiles found within the selected file(s) as shown below. You can select all or only a subset of these profiles to load into the application. Note, the application only supports comparison to one reference beam energy, SSD, and field/applicator size, so use this box to select all desired profiles measured under the same conditions (two notable exceptions to this are [[Output Factor Analysis]] and [[PDD Modeling]]).

[[profile_selection.png]]

Once the desired profiles are selected, click **OK** to load the reference data and process the profiles. The tool will automatically attempt to match the profile header and/or file name to the correct machine, SSD, field/applicator size, and detector. It will update the corresponding dropdown menus to the best match. For more information on file name and header matching, see [[Configuration Options]].

### SNC IC Profiler Buildup

If [Sun Nuclear IC Profiler](https://www.sunnuclear.com/solutions/machineqa/profiler_family) data is loaded, an additional dialog input box will appear asking if additional buildup was added, as shown below. Enter the buildup in millimeters and click **OK** This value should exclude the inherent 9 mm buildup [(Gao, 2009)](http://dx.doi.org/10.1120/jacmp.v17i6.6454) within the IC Profiler. Note, adding buildup assumes that the selected SSD is to the *surface of the added buildup* and not the Profiler, and that the reference origin is relative to the buildup surface (see [[Reference Data]] for more information on defining the origin).

[[icp_buildup.png]]

### Data Processing, Review, and Export

Once matched to a reference dose, the reference profiles corresponding to each measurement will automatically be extracted and plotted in the available figure windows. A [[Gamma Evaluation]] is also performed and plotted on a second y axis overlaying the profiles. To zoom in on a profile, click and drag within a plot. To zoom out, right click and select **Reset to Original View**. If your data includes diagonal profiles, they can also be plotted by selecting the dropdown on the top left corner of each axis and selecting either **P** or **N** for positive or negative diagonals, respectively.

In addition to the plot comparison, various statistics are computed and listed on the Statistics panel. The depth statistics are automatically updated depending on whether the selected energy is a photon (MV) or electron (MeV) beam. 

To apply any additional post-processing to the measured or reference profiles, change one or more of the dropdown menus or inputs listed on the Data Processing Panel, shown below. Changing any of the options will automatically re-process all profiles and update the results.

[[data_processing.png]]

Finally, the statistics and plots can be exported to a folder by clicking **Export Results**. A folder selection modal dialog box will appear allowing you to select where to save the report and plots. For more information on the format of the exported data, as well as other export options available, see [[Export Results]]. You can also clear all data and start over with new profiles by clicking **Clear All Data**.

[[top_menu.png]]

The following page provides information regarding installation and basic use of the Water Tank TPS comparison tool. For detail on more advanced features, select an option under the Extra Features section of the side bar.

## Contents

* [Installation](#installation)
   * [Git-based installation](#git-based-installation)
   * [App-based installation](#app-based-installation)
   * [Compiled installation](#compiled-installation)
* [Getting Started](#getting-started)

## Installation

There are three common methods for installation: git-based, app-based, and compiled. The first two require the user to have MATLAB installed with the Image Processing and Curve Fitting toolboxes (Curve Fitting is only needed if applying [[Profile Smoothing]] or performing [[PDD Modeling]]). For a full list of operating system and software pre-requisites, see [[Software Compatibility]].

### Git-based installation

This installation modality is best suited for people looking to customize this application. From a git-enabled terminal, navigate to the directory you intend to download this application into and then enter the command `git clone --recursive https://github.com/mwgeurts/water_tank`. The `--recursive` flag is important as this application uses submodules to pull code from other projects. Once downloaded, you can edit the `config.txt` as you choose (note, if you want to prevent future syncs from overwriting the config.txt file, simply add it to your `.gitignore` list. 

Alternatively, if you plan to add new features to the tool, you can fork this application (and submodules) to your own account, clone it locally, navigate inside the repository, then add this project as an upstream source using the command `git remote add upstream https://github.com/mwgeurts/water_tank.git`. If you'd like to contribute your improvements to this project, file a pull request.

### App-based installation

This tool can be installed as a MATLAB App by downloading and executing the file [WaterTankAnalysisTool.mlappinstall](https://github.com/mwgeurts/water_tank/blob/master/WaterTankAnalysisTool.mlappinstall) from this repository. MATLAB will prompt you to install an app (or update your existing App if previously downloaded), then add an icon to the Apps tab. Note, if you edit the `config.txt` file, updating the App will overwrite it each time, requiring you to go back and re-customize it.

The MATLAB App installer will be updated for all stable releases as well as works-in-progress that have been reasonably tested. If you notice that the App is not up to date with the latest master version, contact the author.

### Compiled installation

For users that do not have MATLAB, contact the author to request a compiled version of this application. Compiled versions can generally be created for Windows 64-bit and Mac. The MATLAB Component Runtime (MCR) will not be compiled with the tool and must be downloaded from https://www.mathworks.com/products/compiler/matlab-runtime.html. The MCR version will generally be within the last one or two releases.

## Getting Started

Following installation, execute the application through its main function `WaterTankAnalysis`. The tool will automatically change to the working directory.
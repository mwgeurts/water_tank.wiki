This page describes the operating system, hardware, and MATLAB versions required and/or validated for use with this tool. For a list of known issues or to troubleshoot issues with your software and/or hardware environment, see [[Troubleshooting]].

## Contents

* [Operating System and Hardware](#operating-system-and-hardware)
* [MATLAB Version](#matlab-version)
* [MATLAB Toolboxes](#matlab-toolboxes)
* [Measured File Formats](#measured-file-formats)

## Operating System and Hardware

This program has been validated on MacOS High Sierra versions 10.13.3-10.13.5 and Windows 7 SP1 64-bit. It should work on any operating system, so long as a compatible version of MATLAB (git or App based [installation](https://github.com/mwgeurts/water_tank/wiki/Installation-and-Use)) or the MATLAB Component Runtime (compiled [installation](https://github.com/mwgeurts/water_tank/wiki/Installation-and-Use)) is installed. 

If a CUDA-compatible graphics card is installed with appropriate drivers, and the Parallel Computing Toolbox is installed, this application will attempt to use it to speed up interpolation. If not present, the application will automatically revert to CPU-based computation. Refer to [MathWorks documentation](https://www.mathworks.com/help/distcomp/gpu-computing.html) for information and troubleshooting within MATLAB. For a list of CUDA-enabled GPU cards, see [NVIDIA documentation](https://developer.nvidia.com/cuda-gpus). Note, there is no significant performance degradation if a GPU device is not available.

## MATLAB Version

Due to the use of some newer MATLAB functions, this application requires MATLAB R2016a or newer. If you have an older version of MATLAB, contact the author to obtain a compiled version. This application has been validated with version R2016b, R2017a, and R2017b.

## MATLAB Toolboxes

This application uses the Image Processing, Parallel Computing, Curve Fitting, and Statistics and Machine Learning toolboxes. However, only the Image Processing toolbox is required for typical use. Within the Image Processing toolbox, the `dicominfo()` and `dicomread()` functions are used.

The Parallel Computing toolbox is only used if a compatible CUDA-enabled GPU card is installed during [[Gamma Evaluation]] using the `interp1()` function and during reference profile extraction using the `interp3()` function. As discussed before, if this toolbox is not available, the application will automatically revert to CPU versions of the same functions.

The Curve Fitting Toolbox is required during [[Output Factor Analysis]], which uses the `fit()` function, as well as [[Profile Smoothing]], which uses the `smooth()` function. Refer to these wiki pages for more information.

The Statistics and Machine Learning toolbox is required to perform [[PDD Modeling]], which uses the `fitnlm()` function. Refer to that feature's wiki page for more information.

## Measured File Formats

The following table lists exported/save file formats that have been tested and observed to be compatible with this tool, as well as the expected file extension(s). Files with different file extensions can still be loaded into the tool by changing the file browser dialog filter. The Selector column indicates which formats will display a profile selection menu allowing only certain profiles within the file to be loaded. 

| Application/Format | Extension | Selector | Notes |
|--------------------|-----------|----------|-------|
| Eclipse w2CAD | .asc | Yes | |
| Eclipse Line Profile Export | .txt | No | |
| OmniPro RFA300 ASCII BDS | .txt, .asc | Yes | |
| OmniPro V6 RFB | .rfb | Yes | |
| PTW MEPHYSTO ASCII | .mcc | No | Minimal testing has been performed |
| RayStation Physics Export | .csv | Yes | |
| SNC IC Profiler | .prm | No |Supports transverse (IEC X/Y) and diagonal profiles |
| SNC IC Profiler | .txt | No |Supports transverse (IEC X/Y) and diagonal profiles |
| SNC Water Tank | .sncxml | Yes | |
| Standard Imaging TEMS | .csv | No | |
| Standard Imaging DV1D | .csv | No | Only supports depth (IEC Z) profiles |

## Operating System and Hardware

This program has been validated on MacOS High Sierra version 10.13.3 and Windows 7 SP1 64-bit. It should work on any operating system, so long as a compatible version of MATLAB (git or App based [installation](https://github.com/mwgeurts/water_tank/wiki/Installation-and-Use)) or the MATLAB Component Runtime (compiled [installation](https://github.com/mwgeurts/water_tank/wiki/Installation-and-Use)) is installed. 

If a CUDA-compatible graphics card is installed with appropriate drivers, and the Parallel Computing Toolbox is installed, this application will attempt to compute Gamma using GPU-based `interp1` function. If not present, the application will automatically revert to CPU-based computation. Refer to [MathWorks documentation](https://www.mathworks.com/help/distcomp/gpu-computing.html) for information and troubleshooting within MATLAB. For a list of CUDA-enabled GPU cards, see [NVIDIA documentation](https://developer.nvidia.com/cuda-gpus). Note, there is no significant performance degradation if a GPU device is not available.

## MATLAB Version

Due to the use of some newer MATLAB functions, this application requires MATLAB R2016a or newer. If you have an older version of MATLAB, contact the author to obtain a compiled version. This application has been validated with version R2016b, R2017a, and R2017b.

## MATLAB Toolboxes

This application 
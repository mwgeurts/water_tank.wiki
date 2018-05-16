The MATLAB App and compiled versions of this tool inclued several representative reference DICOM RT Dose volumes to illustrate how the tool is used and how reference data is stored. Ultimately, you will want to calculate your own reference data. The following sections describe how to calculate reference dose volumes that are compatible with this tool, and what features exist to help organize them once exported from the TPS.

## Contents

* [Create Reference CT](#create-reference-ct)
* [Calculate Reference Plans](#calculate-reference-plans)
* [Change the Reference Folder Location](#change-the-reference-folder-location)
* [Define Origin](#define-origin)
* [Organize Dose Volumes into Reference Folder](#organize-dose-volumes-into-reference-folder)

## Create Reference CT

The first step in calculating reference dose volumes is to import a phantom CT. If you do not already have one, a [MATLAB script is included](https://github.com/mwgeurts/water_tank/blob/master/CreateReferenceCT.m) to create a 65.1 cm x 65.1 cm x 40.1 cm voxel CT (1 mm<sup>3</sup> resolution) consisting of a uniform 0 HU volume paded by -1024 HU voxels and with DICOM center (0,0,0) centered in the IEC X and Y dimensions and on the positive surface of the 0 HU volume in the IEC Z dimension. A python script is also available for download from the [ray_scripts](https://github.com/mwgeurts/ray_scripts/blob/master/general/CreateReferenceCT.py) repository.

## Calculate Reference Plans

After importing the reference CT, place one beam for each reference field. If using the included Import Reference tool to import and organize reference dose volumes, name each field using the following notation: `Energy_SSD_Field Size`, where `Energy` is the beam energy with units (`6 MV` for photons or `12 MeV` for electrons), SSD is the SSD in cm (the units can optionally be included), and `Field Size` is a description of the field (for example, `10 x 10` for an open 10 cm x 10 cm field) Note that all three parameters may contain spaces and alphanumeric characters, but not underscores (_). 

Calculate each field using the smallest resolution possible and clinical dose algorithm. Then, export the DICOM RT Plan and all individual beam doses to a folder for import into the Water Tank TPS Comparison Tool. Note, the DICOM files may be stored within the same folder or different sub-directories.

A [script is available in the ray_scripts repository](https://github.com/mwgeurts/ray_scripts/blob/master/general/CreateWaterTankPlans.py) to automatically generate a series of jaw defined, EDW, MLC defined, and electron fields for any number of treatment machines and SSD setups in [RayStation](https://www.raysearchlabs.com/raystation/). You will need to edit the machine name list to match your commissioned machines as well as export location within the script prior to use.

## Change the Reference Folder Location

The `REFERENCE_PATH` value specified in the [[Configuration Options]] file `config.txt` determines where the Water Tank TPS Comparison tool will scan for reference dose volumes. By default, the value is `./reference`, which is a sub-folder of the application. If you have installed the tool as an App or installed a compiled version, it may be more logical to change this value to a different location.

## Define Origin

This application uses parses and uses the reference system of the measurement system, which generally is centered in the IEC X and Y dimensions on the beam central axis, with positive depth values (IEC -Z) and an origin at the measurement phantom surface. In order to extract reference dose profiles within the same coordinate system, the measurement reference coordinate system origin in DICOM coordinates must be specified.

There are three ways to define origin for each reference dose:

1. To be prompted each time you load a reference file, set the `ASK_REFERENCE_ISO` flag to 1 in the [[Configuration Options]] file `config.txt`.

1. To apply the same origin to all reference files, set the  `REFERENCE_ORIGINX`, `REFERENCE_ORIGINY`, and `REFERENCE_ORIGINZ` values specified in `config.txt`.

1. To apply different origins to different SSD subfolders, save a file named `origin.txt` in the same subdirectory as the `.dcm` files. Note, using the **Import Reference** function will automatically generate `origin.txt` files assuming that the detector origin is defined along the central axis at the phantom surface.

Depending on whether you use a SSD or SAD setup, your choice of ORIGIN may differ. For SSD setup, it is common for the entire water tank to be moved up or down with changes in SSD. In this situation, if you are using the same CT for reference dose calculation, you will need to change the origin for each SSD as the DICOM position of the water tank origin is changing. For SAD setup, where the water level changes with SSD but the scan coordinate system does not change, or when using planar detector arrays where additional buildup is added on top without moving the couch, the origin would not change between different SSD reference files.

## Organize Dose Volumes into Reference Folder

Once the DICOM RT Plan and DICOM RT Beam Dose for each field is exported, launch the Water Tank TPS Comparison Tool and click **Import Reference**. A folder selection modal dialog box will appear. Navigate to the folder containing the DICOM files, then click **OK**. The function will scan through all files, identify beam dose volumes, and copy them into the reference folder using the following folder structure: 

```
Machine Name
  -> Energy
    -> SSD
      -> Field Size.dcm
```

This folder scheme is important. When the Water Tank TPS Comparison Tool application loads, it scans the configured reference folder for machine folders, populating the result with the **Treatment System** selection menu. Under the machine folder, the second level of folders is used to populate the **Beam Energy** selection menu. The third folder level populates the **SSD/Medium** selection menu, and the DICOM file name (minus the `.dcm` extension) populates the **Field/Applicator** selection mem.

Depending on the [[Configuration Options]], the processed volumes may be compressed and/or masked to reduce space. By default, the volumes are compressed and only the dose data along the transverse/sagittal/coronal and (45&deg;) diagonal axes is retained. This significantly reduces (by a factor of 15 to 20) the size of the reference folder. If you plan to collect off-axis cross-line or in-line profiles, you can disable these values by setting the `MASK_REFERENCE` value to 0.
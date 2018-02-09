The MATLAB App and compiled versions of this tool inclued several representative reference DICOM RT Dose volumes to illustrate how the tool is used and how reference data is stored. Ultimately, you will want to calculate your own reference data. The following sections describe how to calculate reference dose volumes that are compatible with this tool, and what features exist to help organize them once exported from the TPS.

## Contents

* [Create Reference CT](#create-reference-ct)
* [Calculate Reference Plans](#calculate-reference-plans)
* [Organize Dose Volumes into Reference Folder](#organize-dose-volumes-into-reference-folder)

## Create Reference CT

The first step in calculating reference dose volumes is to import a phantom CT. If you do not already have one, a [MATLAB script is included](https://github.com/mwgeurts/water_tank/blob/master/CreateReferenceCT.m) to create a 65.1 cm x 65.1 cm x 40.1 cm voxel CT (1 mm<sup>3</sup> resolution) consisting of a uniform 0 HU volume paded by -1024 HU voxels and with DICOM center (0,0,0) centered in the IEC X and Y dimensions and on the positive surface of the 0 HU volume in the IEC Z dimension. A python script is also available for download from the [ray_scripts repository](https://github.com/mwgeurts/ray_scripts).

## Calculate Reference Plans

After importing the reference CT, place one beam for each reference field. If using the included Import Reference tool to import and organize reference dose volumes, name each field using the following notation: `Energy_SSD_Field Size`, where `Energy` is the beam energy with units (`6 MV` for photons or `12 MeV` for electrons), SSD is the SSD in cm (the units can optionally be included), and `Field Size` is a description of the field (for example, `10 x 10` for an open 10 cm x 10 cm field) Note that all three parameters may contain spaces and alphanumeric characters, but not underscores (_). 

Calculate each field using the smallest resolution possible and clinical dose algorithm. Then, export the DICOM RT Plan and all individual beam doses to a folder for import into the Water Tank TPS Comparison Tool.

A [script is available in the ray_scripts repository](https://github.com/mwgeurts/ray_scripts) to automatically generate a series of jaw defined, EDW, MLC defined, and electron fields for any number of treatment machines and SSD setups in RayStation. You will need to edit the machine name list to match your commissioned machines as well as export location within the script prior to use.

## Organize Dose Volumes into Reference Folder

Once the DICOM RT Plan and DICOM RT Beam Dose for each field is exported, launch the Water Tank TPS Comparison Tool and click **Import Reference**. A modal dialog folder selection box 
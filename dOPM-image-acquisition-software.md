# Introduction

<img src="https://github.com/ImperialCollegeLondon/oblique-plane-microscopy/blob/main/Nikon_acquisition_software_guides/pictures/JOBsExplorer.PNG" width="400" height="400">

The screenshot above shows JOBS Explorer within NIS-Elements. Familiarise youreself with this and the use of JOBS scripts by using the help documentation within NIS-Elements.

A typical acquisition would consist of the following in this order:

1. Select a x4/10x/20x long working distance air objective
2. Get plate z profile: uses GetPlateZProfile.bin
3. Do prefind with brightfield wide-field imaging
4. Manually select regions of interest from prefind data
5. Switch to water immersion 60x objective
6. Adjust prefind position list of regions of interest so all regions are centred in xyz on microscopes frames dOPM acquisition volume space: uses PrefindPoints.bin
7. Image beads before acquisition: uses dOPM_acquisition.bin
8. Do brightfield 60x images of region of interest point list: uses Brightfield.bin
9. Do dOPM timelapse acquisition of region of interest point list: uses dOPM_acquisition.bin
10. Do brightfield 60x images of region of interest point list: uses Brightfield.bin
11. Image beads after acquisition: uses dOPM_acquisition.bin

# How to import and export .bin files

## Import
Use the yellow icon with the arrow to import .bin files from this repo into NIS-Elements 

<img src="https://github.com/ImperialCollegeLondon/oblique-plane-microscopy/blob/main/Nikon_acquisition_software_guides/pictures/JOBsExplorerImportJOBDefinitions.PNG" width="400" height="100">

## Export
Right click on the JOBS scripts explorer window space to export .bin files from NIS0-Elements

<img src="https://github.com/ImperialCollegeLondon/oblique-plane-microscopy/blob/main/Nikon_acquisition_software_guides/pictures/JOBsExplorer_ExportJOBDefinitions.PNG" width="400" height="400">

![asdf](../blob/master/Nikon_acquisition_software_guides/pictures/JOBsExplorerImportJOBDefinitions.PNG)

# NIS Elements JOBS scripts

Get plate z profile
- [Guide](../blob/master/Nikon_acquisition_software_guides/GetPlateZProfile.pdf)
- [Binary](../blob/master/Nikon_acquisition_software_guides/GetPlateZProfile.bin)

Prefind JOBS script
- [Guide](../blob/master/Nikon_acquisition_software_guides/Prefind_JOBS_script.pdf)
- [Binary](../blob/master/Nikon_acquisition_software_guides/PrefindPoints.bin)

Adjust focus on points
- [Guide](../blob/master/Nikon_acquisition_software_guides/Adjust_focus_on_points_guide.pdf)
- [Binary](../blob/master/Nikon_acquisition_software_guides/AdjustFocusOnPoints.bin)

Brightfield
- [Guide](../blob/master/Nikon_acquisition_software_guides/Brightfield.pdf)
- [Binary](../blob/master/Nikon_acquisition_software_guides/Brightfield.bin)

Acquisition and beads acquisition JOBS script
- [Guide for image acquisition](../blob/master/Nikon_acquisition_software_guides/Acquisition_JOBS_script.pdf)
- [Guide for bead acquisition](../blob/master/Nikon_acquisition_software_guides/Acquisition_beads_JOBS_script.pdf)
- [Binary](../blob/master/Nikon_acquisition_software_guides/dOPM_acquisition.bin)

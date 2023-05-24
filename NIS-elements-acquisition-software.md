# First draft of simple guide to get started

# dOPM_Shared_NIS_binaries #

Use the pdfs hyperlinked below as guides while running NIS-elements and having imported the binaries.

This readme needs directions on how to organise a JOBS database. 

worth noting that this is all Nikon NIS-Elements functionality so can be looked up in NIS-Elements help documentation.

## Introduction
The screenshot below shows JOBS explorer within NIS-Elements. Familiarise youreself with this and the use of JOBS scripts by using the help documentation within NIS-Elements.

The scripts in the screenshots are some simple routines we routinely use.

A typical acquisition would consist of the following in this order:

With x4/10x/20x, long working distance, air objectives:
1 - get plate z profile: uses GetPlateZProfile.bin
2 - do prefind with brightfield wide-field imaging
3 - manually select regions of interest from prefind data

Switch to water immersion 60X objective
4 - adjust prefind position list of regions of interest so all regions are centred in xyz on microscopes frames dOPM acquisition volume space: uses PrefindPoints.bin
5 - image beads before acquisition: uses dOPM_acquisition.bin
6 - do brightfield 60x images of region of interest point list: uses Brightfield.bin
7 - do dOPM timelapse acquisition of region of interest point list: uses dOPM_acquisition.bin
8 - do brightfield 60x images of region of interest point list: uses Brightfield.bin
9 - image beads after acquisition: uses dOPM_acquisition.bin

Notes to worry about for another day:
Ideally the multiwell plate will have a well with beads in 3D
Ideally some sample will not be timelapse imaged so you can control for light-dose 


<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/Nikon_acquisition_software_guide/pictures/JOBsExplorer.PNG" width="400" height="400">


## How to import and export .bin files

### Import
Use the yellow icon with the arrow to import .bin files from this repo into NIS-Elements 

<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/Nikon_acquisition_software_guide/pictures/JOBsExplorerImportJOBDefinitions.PNG" width="400" height="100">


### Export
Right click on the JOBS scripts explorer window space to export .bin files from NIS0-Elements

<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/Nikon_acquisition_software_guide/pictures//JOBsExplorer_ExportJOBDefinitions.PNG" width="400" height="400">


## Guides to using the scripts in this repo:

* [Get Plate Z Profile](https://github.com/FLIMinator/dOPM_Shared_NIS_binaries/blob/v3/GetPlateZProfile.pdf)
: uses GetPlateZProfile.bin

* [Generate point list from prefind acquisition - tile scan, zstacks of wells of interest](https://github.com/FLIMinator/dOPM_Shared_NIS_binaries/blob/v3/Prefind_JOBS_script.pdf)
: uses PrefindPoints.bin

* [Collect brightfield images of regions of interest from point list](https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/Nikon_acquisition_software_guide/Brightfield.pdf)
: uses Brightfield.bin

* [Acquire beads for dOPM view registration - beads](https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/Nikon_acquisition_software_guide/Acquisition_beads_JOBS_script.pdf)
: uses dOPM_acquisition.bin

* [Acquire data, multipoint, dOPM, multicolor timelapse acquisition - data](https://github.com/FLIMinator/dOPM_Shared_NIS_binaries/blob/v3/Acquisition_JOBS_script.pdf)
: uses dOPM_acquisition.bin

* [Adjust focus on points - refine point list for dOPM](https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/Nikon_acquisition_software_guide/Adjust_focus_on_points_guide.pdf)
: uses AdjustFocusOnPoints.bin

# Detailed notes - work in progress

## Introduction

The hardware control is based around Nikons NIS-Elements software.
https://www.microscope.healthcare.nikon.com/products/software/nis-elements

I've uploaded the [pdf manual](https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/commercial_manuals/user_guide_nis-elements_ar.pdf) for the version we use. Also the software comes with a help tool that you should become familiar with when learning how to use the system as all definitions are provided through this.

[Mach3Manual](https://github.com/FLIMinator/Mach3Manual): Software reference
* [Getting Started](https://github.com/FLIMinator/Mach3Manual/wiki/Getting-Started)
* [NIS elements: hardware configuration](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:hardware-configuration)
* [NIS elements: optical configuration](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:optical-configuration)
* [NIS elements: macros](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:macros)
* [NIS elements: Ti2 configuration](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:Ti2-configuration)
* [NIS elements: initiating stage](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:initiating-stage)
* [NIS elements: system diagnostics](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:system-diagnostics)
* [NIS elements: position-lists](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:position-lists)
* [NIS elements: ND-acquisition](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:ND-acquisition)
* [NIS elements: JOBs](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:JOBs)
* [NIS elements: Perfect Focus-(PFS)](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:Perfect-Focus-(PFS))
* [NIS elements: Wide-field-imaging](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:Wide-field-imaging)
* [NIS elements: dOPM-imaging](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:dOPM-imaging)
* [NIS elements: XYZ control](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:XYZ-control)
* [NIS elements: Experiment-checklist](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:Experiment-checklist)
* [NIS elements: Multi-point acquisitions](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:Multi-point-acquisitions)
* [NIS elements: Time-lapse acquisitions](https://github.com/FLIMinator/Mach3Manual/wiki/NIS-elements:Time-lapse-acquisitions)
* [Light-sheets-mirror-control](https://github.com/FLIMinator/Mach3Manual/wiki/Light-sheets-mirror-controls)
* [Laser-controls](https://github.com/FLIMinator/Mach3Manual/wiki/Laser-controls)
* [dOPM scanning mirrors control](https://github.com/FLIMinator/Mach3Manual/wiki/dOPM-scanning-mirrors-control)
* [deskewing and fusing data](https://github.com/FLIMinator/Mach3Manual/wiki/deskewing-and-fusing-data)

## For developers
[Mach3Manual](https://github.com/FLIMinator/Mach3Manual/wiki#mach3-dopm_manual): Editing Hardware Reference

## Introduction

The dOPM system described in this manual is based on an Eclipse Ti2-E which is the motorised version of the Eclipse Ti2-E series.

In particular each system comes with a hardcopy of the Nikon Eclipse Ti2-E manual. Also check the online resources:

https://www.microscope.healthcare.nikon.com/products/inverted-microscopes/eclipse-ti2-series
https://www.microscope.healthcare.nikon.com/resources

## Photo of system

photo of system at IRB in 2022.

<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/IRB_lab_photo.png" width="488" height="357">

photo of dOPM optics at IRB in 2022.

<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/photo_of_dOPM_optics.JPG"  width="300" height="400">

## Diagram

<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/screenshots/nis-device-manager-hardware_dopm.PNG" width="800" height="480">

diagram from NIS-Elements showing how the hardware components are connected.

Comment TS: Could you maybe include how to get to this panel in the software?

## Parts List

### Determining filter setup within NIS-Elements

Each dOPM system should be using the same laser lines and emission filters and dichroics. Bear in mind that the Ti2 frame may have some extra dichroics in the upper and lower turrets.

To confirm which filters are in use, short of physically checking the labels on the filters, you can check the configuration of filter wheels in NIS-elements. When the system was first installed the filters should have been manually entered into the hardware configuration definition within NIS-elements.

<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/screenshots/NIS-elements-filters.png" width="300" height="225">

From the screenshot you can see an upper turret, lower turret. Also, 'Filter A' which refers to the filters that are in the Sutter filter wheel use in the dOPM detection path.

### Nikon Ti2 Frame filter cubes

Comment TS: a brief explanation about the function of the lower and upper filter would be nice at this section (or a hyperlink to the respective page)

For the Nikon frame there is a lower and upper filter cube turret. For future upgrades there is a mirror in the upper turret. For the lower turret one of the following filter cubes is removed (probably the DAPI - check system setup) to allow clear path to dOPM optics.

Upper and lower turrets for filter wheel - we only use the lower one in the current implementation. For the upper turret there should be no filters or mirrors in the current implementation. 

Called the 'Stage up kit' the version of the Nikon Eclipse Ti2-E frame we have has this which allows for an additional filter cube wheel to combine more light-paths. For our purposes this is for future upgrades and not currently being used.

https://downloads.microscope.healthcare.nikon.com/phase4/literature/Brochures/Ti2_2CE-MPOH-1.pdf

#### Lower Filter Cube Turret

Comment TS: is it possible to make a table here instead to provide an easier overview?

- MXR00303 DAPI-5060C Filter Cube
Excitation: EX 377/50 Dicroic Mirror DM 409 Barrier Filter: BA 447/60
DAPI, Hoechst, AMCA, BFP, Alexa Fluor 350 For Higher Brightness

- MXR00304 CFP-2432C Filter Cube
CFP-2432C Filter Cube consisting of Exciter EX438/24, Dichroic DM458,
Emitter BA483/32. Replaces MBE43110 (CFP HQ)

- MXR00306 GFP-1828A Filter Cube
Excitation: EX 482/18 Dicroic Mirror DM 495 Barrier Filter: BA 520/28
GFP, eGFP, DiO, Cy2, YOYO-1, YO-PRO-1 For Higher Contrast

- MXR00310 YFP-2427B Filter Cube
YFP-2427C Filter Cube consisting of Exciter EX500/24, Dichroic DM520,
Emitter BA542/27. Replaces MBE44900 (YFP HQ)

- MXR00313 TXRED-4040C Filter Cube
Excitation: EX 562/40 Dicroic Mirror DM 593 Barrier Filter: BA 624/40
Texas Red, Cy3.5, 5-ROX, Mitotracker Red, Alexa Fluor 568, Alexa Fluor
594

- MXR00315 Cy5-4040C Filter Cube 1
Excitation: EX 628/40 Dicroic Mirror DM 660 Barrier Filter: BA 692/40
Cy5, APC, DiD, Alexa Fluor 647, Alexa Fluor 660

<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

MXR00303 DAPI-5060C Filter Cube Excitation: EX 377/50 Dicroic Mirror DM 409 Barrier Filter: BA 447/60 DAPI, Hoechst, AMCA, BFP, Alexa Fluor 350 For Higher Brightness
--
MXR00304 CFP-2432C Filter Cube CFP-2432C Filter Cube consisting of Exciter EX438/24, Dichroic DM458, Emitter BA483/32. Replaces MBE43110 (CFP HQ)
MXR00306 GFP-1828A Filter Cube Excitation: EX 482/18 Dicroic Mirror DM 495 Barrier Filter: BA 520/28 GFP, eGFP, DiO, Cy2, YOYO-1, YO-PRO-1 For Higher Contrast
MXR00310 YFP-2427B Filter Cube YFP-2427C Filter Cube consisting of Exciter EX500/24, Dichroic DM520, Emitter BA542/27. Replaces MBE44900 (YFP HQ)
MXR00313 TXRED-4040C Filter Cube Excitation: EX 562/40 Dicroic Mirror DM 593 Barrier Filter: BA 624/40 Texas Red, Cy3.5, 5-ROX, Mitotracker Red, Alexa Fluor 568, Alexa Fluor 594
MXR00315 Cy5-4040C Filter Cube 1 Excitation: EX 628/40 Dicroic Mirror DM 660 Barrier Filter: BA 692/40 Cy5, APC, DiD, Alexa Fluor 647, Alexa Fluor 660

<!--EndFragment-->

#### Upper Filter Cube Turret

- 1CRP8610 
P861/100/254 - High quality 100% mirror for switching optical pathways
(25x40mm)

### dOPM emission filters

As of 2023/02/26 here is a snapshot of filters that should be in each systems Sutter filter wheel.

Note that each system might have extra or different filters and these can be accessed via the nis elements software as shown in the screenshot above.

Imperial |  
-- | --
Filter Matched Ex (nm) | Em (nm) | Performance
445 | FF02-483/32 | good
488 | FF03-525/50 | good
515 | FF01-542/20 | good
561 | FF01-600/52 | good
642 | FF01-698/70 | good
  |   |  
Edinburgh |  
Filter Matched Ex (nm) | Em (nm) | Performance
445 | FF01-483/32 | issue with bleedthrough
445 | FF01-482/18 | good
488 | FF01-525/45 | good
515 | FF01-542/20 | good
561 | FF01-609/54 | good
642 | FF01-697/58 | good
  |   |  
Crick |  
Filter Matched Ex (nm) | Em (nm) | Performance
445 | FF01-483/32 | good
445 | FF01-482/18 | good
488 | FF01-525/45 | good
515 | FF01-542/20 | good
561 | FF01-609/54 | good
642 | FF01-697/58 | good
642 | FF01-698/70 | issue with bleedthrough
  |   |  
IRB |  
Filter Matched Ex (nm) | Em (nm) | Performance
445 | FF01-483/32 | good
445 | FF01-482/18 | good
488 | FF01-525/45 | issue with bleedthrough
515 | FF01-542/20 | good
561 | FF01-609/54 | good
642 | FF01-697/58 | good
  |   |  
ICR |  
Filter Matched Ex (nm) | Em (nm) | Performance
445 | FF01-483/32 | good
445 | FF01-482/18 | good
488 | FF01-525/45 | issue with bleedthrough
515 | FF01-542/20 | good
561 | FF01-609/54 | good
642 | FF01-697/58 | good



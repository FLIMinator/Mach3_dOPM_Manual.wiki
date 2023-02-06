[Mach3Manual](https://github.com/FLIMinator/Mach3Manual/wiki#mach3-dopm_manual): Editing Hardware Reference

## Photo of system

photo of system at IRB in 2022.

<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/IRB_lab_photo.png" width="488" height="357">

photo of dOPM optics at IRB in 2022.

<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/photo_of_dOPM_optics.JPG"  width="300" height="400">

## Diagram

<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/screenshots/nis-device-manager-hardware_dopm.PNG" width="900" height="540">

diagram from NIS-Elements showing how the hardware components are connected.

## Parts List

### Determining filter setup within NIS-Elements

Each dOPM system should be using the same laser lines and emission filters and dichroics. Bear in mind that the Ti2 frame may have some extra dichroics in the upper and lower turrets.

To confirm which filters are in use, short of physically checking the labels on the filters, you can check the configuration of filter wheels in NIS-elements. When the system was first installed the filters should have been manually entered into the hardware configuration definition within NIS-elements.

<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/screenshots/NIS-elements-filters.png" width="300" height="225">

### Nikon Ti2 Frame filter cubes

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




[Mach3Manual](https://github.com/FLIMinator/Mach3Manual/wiki#mach3-dopm_manual): Editing Hardware Reference

* [Hardware control](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Hardware-reference#hardware-control)
* [Photo of microscope](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Hardware-reference#photo-of-system)
* [Diagram of hardware from Nikon software](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Hardware-reference#diagram-of-devices-from-nis-elements)
* [Hardware List](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Hardware-reference#parts-list)
* [Start-up/shutdown checklist](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Hardware-reference#starting-upshutting-down-checklist)

## Introduction

The dOPM system described in this manual is based on an Eclipse Ti2-E which is the motorised version of the Eclipse Ti2-E series.

In particular each system comes with a hardcopy of the Nikon Eclipse Ti2-E manual. Also check the online resources:

https://www.microscope.healthcare.nikon.com/products/inverted-microscopes/eclipse-ti2-series
https://www.microscope.healthcare.nikon.com/resources

## Hardware control

### Controlling Nikon Ti2-E microscope

The motorised Nikon Ti2-E microscope can be controlled with buttons on frame and through NIS-elements. See the following link for a detailed discussion about common routines we use in NIS-elements software.

### Controlling light-sheet motorised mirrors

We use the Picomotor software to move the mirrors. More details will go here shortly.

### Controlling lasers in omicron software

We use the Omicron control software for low level control of lasers and the NIS-elements software for communicating with the lasers via the DAQ box. More details will go here shortly in addition to common routines we use in NIS-elements software.

### Controlling dOPM refocussing prism mirrors

We use the pikromove software for low level control of the linear actuator that the prism mirrors are mounted on. We use NIS-elements software to communicate with the actuator via the DAQ box. More details will go here shortly in addition to common routines we use in NIS-elements software.

See the PI icon on the toolbar or search 'Pikromove' in windows home tab.

![](https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/screenshots/pikromove_tool.JPG)

If you cannot see USB connection of your device here then it is not connected to the computer.
![](https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/screenshots/run_pikromove_tool_first_step_USB_connection.JPG)

Try referencing axis, similar to autozero it allows axis to find its location and check it's working correctly.
![](https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/screenshots/try_referencing_axis.JPG)

If previously the pimag was run in external voltage control mode as we want it to be when communicating to it via nis-elements then the this step will not work.
![](https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/screenshots/unreferenced_pikromove.JPG)

Before running this step below you must turn on the servo control. If not sure contact someone. 
![](https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/screenshots/pikromove_run_macro_to_set_external_voltage_command.JPG)

A few more details are needed for above to be clear.

If you power cycle the stage controller buy pulling out the plug then you should be able to connect and reference/autozero and then turn on the servo and then run the macro with the commands to set the stage controller so it response to analog voltages sent by the DAQ box. The DAQ box is controlled by NIS-elements - see DAQ box + NIS info for details.

## Photo of system

Photo of system at IRB in 2022 |  Photo of dOPM optics at IRB in 2022
:-------------------------:|:-------------------------:
<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/IRB_lab_photo.png" width="488" height="357">  |  <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/photo_of_dOPM_optics.JPG"  width="300" height="400">


## Diagram of devices from NIS-Elements

Click Device Manager in Device Tab |  Device Manager
:-------------------------:|:-------------------------:
<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/screenshots/Devices_tab.PNG" width="264" height="550">  |  <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/screenshots/nis-device-manager-hardware_dopm.PNG" width="800" height="480">

Diagram from NIS-Elements showing how the hardware components are connected.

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

|Lower Filter Cube Turret |  
-- | --
Cube name | Description |
MXR00303 DAPI-5060C Filter Cube | Excitation: EX 377/50 Dicroic Mirror DM 409 Barrier Filter: BA 447/60|
MXR00304 CFP-2432C Filter Cube | Excitation: EX 377/50 Dicroic Mirror DM 409 Barrier Filter: BA 447/60|
MXR00306 GFP-1828A Filter Cube | Excitation: EX 377/50 Dicroic Mirror DM 409 Barrier Filter: BA 447/60|
MXR00310 YFP-2427B Filter Cube | Excitation: EX 377/50 Dicroic Mirror DM 409 Barrier Filter: BA 447/60|
MXR00313 TXRED-4040C Filter Cube | Excitation: EX 377/50 Dicroic Mirror DM 409 Barrier Filter: BA 447/60|
MXR00315 Cy5-4040C Filter Cube  | Excitation: EX 377/50 Dicroic Mirror DM 409 Barrier Filter: BA 447/60|
| |
|**Upper Filter Cube Turret** | 
1CRP8610 | P861/100/254, High quality 100% mirror for switching optical pathways (25x40mm)|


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


## Starting-up/shutting down checklist
   * cameras, turn on dOPM from power brick outside dOPM enclosure
   * dOPM camera water cooling, check reservoir
   * lasers, turn on at Omicron software, check actually on before assuming they are warming up
   * water immersion pump, check reservoir
   * CO2, regulator at wall/cylinder, regulator at input to okolabs mixer
   * air pump for 5% CO2
   * microscope frame
   * CoolLED epifluorescence box
   * okolab enclosure environment control
   * sutter filter wheel
   * **normally always left on:**
      * remote refocus objective heater 
      * picomotors for controlling light-sheet mirrors
      * pimag linear actuator for scanning dOPM remote refocus mirrors
      * microscope control box
      * XY stage



***



| Step| Hardware |Photo |Notes|
|-----|-----|--------|-|
|1| Microscope control box  | <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/microscope_control_box.jpg" width="1500" height="200">| This should be left on even when not using the microscope - see Nikon manual/consult Nikon   |     
|2| Microscope | <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/microscope.jpg" width="300" height="200">| This is where we power the microscope on and off  - see Nikon manual/consult Nikon   |   
|3| Microscope enclosure temp control | <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/oko_labs_enclosure_controller.jpg" width="300" height="200">| This controls the Okolab enclosure temperature - see Okolab environment control manuals. Normally we’d run this at 37 degrees for live imaging   |   
|4| Microscope enclosure humidity control | <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/okolabs_humidifier%23.jpg" width="300" height="200">| This is the humidifier for the mixed gas feed, typically 5% CO2  - see Okolab environment control manuals. Normally we’d check this at the start of the experiment to make sure it is topped up.   |   
|5| USB peripherals | <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/usb_hubs.jpg" width="300" height="200">| These UBS expand the number of ports available on the acquisition computer in order to communicate with all of the peripherals   | 
|6| dOPM lasers | <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/laser_key_switches.jpg" width="300" height="200">| There are 5 laser control boxes for the dOPM system. They need to be enabled before turning on the lasers in the Omicron control software on the computer. See laser manuals for details of control boxes.   |     
|7| sCMOS Hamamatsu Fusion cameras | <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/scmos_cameras.jpg" width="300" height="200">| There are 5 laser control boxes for the dOPM system. They need to be enabled before turning on the lasers in the Omicron control software on the computer. See laser manuals for details of control boxes.   | 
|8| dOPM sCMOS Hamamatsu Fusion camera water cooling | <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/camera_cooling_unit.jpg" width="300" height="200">| There are 5 laser control boxes for the dOPM system. They need to be enabled before turning on the lasers in the Omicron control software on the computer. See laser manuals for details of control boxes.  | 
|9| dOPM remote refocus scanning mirror actuator control box| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/pimag_contol_box.png" width="300" height="200">| Power/control box for the PImag. This is normally always left on. See manual for details. In most systems this is inside the dOPM enclosure.   | 
|10| dOPM remote refocus scanning mirror actuator |<img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/pimag_actuator.png" width="300" height="200">|  Power/control box for the PImag. This is normally always left on. See manual for details. In most systems this is inside the dOPM enclosure.   | 
|11| dOPM filter wheel| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/sutter_filter_wheel_control_box.jpg" width="300" height="200">| Filter wheel for the dOPM emission path. This can be switched off/on for each experiment. | 
|12| XY Stage| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/XY_stage_controller.jpg" width="300" height="200">| Control box for XY stage should be left on. If turned off, sample holders need to be recalibrated in nis-elements.   | 
|12| Peristaltic pump for water immersion| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/peristaltic_pump_for_water_cap.jpg" width="300" height="200">| dOPM system works with the 60x water immersion objective only. Water immersion system consists of a 50 ml syringe as a reservoir for ultra pure type one water - the purest form of water to avoid damaging the microscope objective. The peristaltic pump draws water from the syringe. See manual for details of operation. This should be turned on/off for each experiment. Warning - risk of flooding the microscope objective turret if not monitored. | 
|13| Peristaltic pump for water immersion| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/syringe_water_resoviour_for_water_cap.jpg" width="300" height="200">| dOPM system works with the 60x water immersion objective only. Water immersion system consists of a 50 ml syringe as a reservoir for ultra pure type one water - the purest form of water to avoid damaging the microscope objective. The peristaltic pump draws water from the syringe. See manual for details of operation. This should be turned on/off for each experiment. Warning - risk of flooding the microscope objective turret if not monitored.  | 
|13| LED box for epi-illumination| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/LED_light_source_epillumination.jpg" width="300" height="200">| LED light source box for wide field epi-illumination imaging. This should be turned on/off for each experiment.  | 
|14| Objective O2 heater| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/objective_heater_O2.jpg" width="300" height="200">| Heater for objective #2 in dOPM enclosure - see dOPM optics diagram for context. This heater needs to be on at least an hour before alignment and imaging to ensure that it has stabilised. In general, always leaving this turned on. The top image is the type of controller for the heater used at ICR, IGC, Imperial and Crick. The bottom image is for the type used at IRB which looks the same as the Okolabs enclosure control box above.  | 
|15| Objective O2 heater @ IRB| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/objective_heater_O2_IRB.jpg" width="300" height="200">| Heater for objective #2 in dOPM enclosure - see dOPM optics diagram for context. This heater needs to be on at least an hour before alignment and imaging to ensure that it has stabilised. In general, always leaving this turned on. The top image is the type of controller for the heater used at ICR, IGC, Imperial and Crick. The bottom image is for the type used at IRB which looks the same as the Okolabs enclosure control box above.  | 
|16| air pump for CO2 mixer| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/air_pump_C02_mixer.jpg" width="300" height="200">| Top image shows the air pump used for mixing the gas. Next image shows the gas regulator positioned before the analog gas mixer. Next image shows the analog gas mixer. Imperial and IGC use premixed 5% C02 gas and direct it into one of the inlets of the gas mixer. The air pump is not used in this case. At ICR, IRB, Crick and the room is supplied with pure CO2 and needs to be mixed with air. The air pump is used in this case. See oko labs gas mixer manual for details.   | 
|17| CO2 pressure regulator| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/CO2_pressure_gauge_regulator.jpg" width="300" height="200">| is not used in this case. At ICR, IRB, Crick and the room is supplied with pure CO2 and needs to be mixed with air. The air pump is used in this case. See oko labs gas mixer manual for details. | 
|18| CO2/Air mixer front| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/CO2_mixer.jpg" width="300" height="200">| Next image shows how the mixer has the CO2 inlet blocked for only using the air inlet with premixed 5%CO2 gas - as used at Imperial and IGC. The block is made with a rubber bung with a whole for a pipe in it connected to the mixer and the other end connected to a 15 ml Falcon tube. There are many ways to seal this inlet.  | 
|19| CO2/Air mixer behind| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/CO2_mixer_behind.jpg" width="300" height="200"> |  Next image shows how the mixer has the CO2 inlet blocked for only using the air inlet with premixed 5%CO2 gas - as used at Imperial and IGC. The block is made with a rubber bung with a whole for a pipe in it connected to the mixer and the other end connected to a 15 ml Falcon tube. There are many ways to seal this inlet.  | 
|20|USB temp monitor| <img src="https://github.com/FLIMinator/Mach3_dOPM_Manual/blob/main/hardware_photos/temp_control_unit.jpg" width="300" height="200">| This can be used for monitoring the temperature inside the dOPM optics enclosure in case optical alignment seems to be instable | 
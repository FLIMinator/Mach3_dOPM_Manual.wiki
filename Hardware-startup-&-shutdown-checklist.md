# Summary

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
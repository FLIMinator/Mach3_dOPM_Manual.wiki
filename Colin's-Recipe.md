# Summary document 
laser beam blah blah

[feedback welcome!](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Colin's-Recipe#feedback-on-this-document)

[Which water and when?](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Colin's-Recipe#which-water-and-when)

[Potential preliminary investigations](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Colin's-Recipe#potential-preliminary-investigations)

[dOPM assay design](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Colin's-Recipe#dopm-assay-design)
[Setting up system checklist ](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Colin's-Recipe#setting-up-system-checklist)

[Acquisition summary](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Colin's-Recipe#acquisition-recipe-summary)

[Starting-up/shutting down checklist](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Colin's-Recipe#starting-upshutting-down-checklist)

[Data checklist](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Colin's-Recipe#starting-upshutting-down-checklist)

[Computer checklist](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Colin's-Recipe#data-checklist)

[Computer checklist](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Colin's-Recipe#computer-checklist)

### Which water and when?
   * type 1 ultra pure mq water in water immersion reservoir
   * type 1 ultra pure mq water in gas humidifier
   * distilled water for dOPM camera water cooling system

### Potential preliminary investigations
   * wide-field transillumination or epifluorescence single point or time-lapse
   * fixed samples
   * confocal microscopy
   * single view dOPM

### dOPM assay design
   * #1.5 coverslip bottom
   * organoid wells
   * beads in same gel type as sample
   * excel plate-map

### Setting up system checklist 

   * NIS-elements configuration checklist
 
   * stuff to do hopefully once a month orc less
       * calibrate the O2 heater
       * calibrate the okolab temperature control
       * calibrate flow rate of water immersion peristaltic pump

   * stuff to do week(s) in advance of time critical work
       * check stock of beads
       * check stock of suitable sample holder e.g. multi-well plates
       * check stock of gel for 3D assays e.g. matrigel
       * if using CO2 cylinders check if they need replacing
       * design dOPM experiment + preliminaries

   * stuff to do the day before
       * turn on okolab enclosure environment control
       * turn on all hardware - except lasers & water immersion
       * check hard disk space    
       * check water immersion reservoir
       * check gas humidifier reservoir
       * check camera cooling system reservoir 

   * stuff to do on the day 
       * turn on lasers, allocate an hour warm-up at least
       * water immersion, submerge objective so water at tip hour before imaging beads

### Acquisition summary

   1. dry step with low mag, air objectives, 4x/10x/20x
      * prefind organoids JOBS script etc
      * collect widefield brightfield/epifluorescence JOBS script etc

   2. wet step with water immersion 60x
      * setting/checking up 60x water immersion correction collar
      * setting/checking up light-sheet co-alignment with dOPM image plane 
      * setting/checking up dOPM view offsets
      * image bead volume with dOPM and co-register dOPM views in ImageJ
      * adjusting focus on prefind list JOBS script etc
      * collect widefield brightfield/epifluorescence JOBS script etc
      * acquisition JOBS script etc

### Starting-up/shutting down checklist
   * cameras, turn on dOPM from power brick outside dOPM enclosure
   * dOPM camera water cooling, check reservoir
   * lasers, turn on at Omicron software, check actually on before assuming they are warming up
   * water immersion pump, check reservoir
   * CO2, regulator at wall/cylinder, regulator at input to okolabs mixer
   * air pump for 5% CO2
   * XY-stage - this should be left on 
   * microscope frame
   * microscope control box - this should be left on
   * CoolLED epifluorescence box
   * remote refocus objective heater - this should be left on
   * okolab enclosure environment control
   * sutter filter wheel
   * picomotors for controlling light-sheet mirrors - normally left always on
   * pimag linear actuator for scanning dOPM remote refocus mirrors - normally left always on
   * remote refocus objective heater - normally left always on

### Data checklist

1. before experiment
   * clear local storage disk space

2. During experiment
   * follow a planned directory/file structure
   * plate-map
   * metadata
   * Omicron laser powers recorded
   * biology notes
   * experiment issue notes

2. after experiment
   * backup data
   * start processing data

### Computer checklist
explore this stuff week before time critical experiments as software updates can be problematic (but are often required)
   * windows updates
   * nikon nis-elements updates
   * camera driver updates
  
   
# Feedback on this document

Put feedback here as markdown structure gets a bit messy if annotating the above text directly

# quick summary of what we do

## summary

* potential preliminary investigations
   * wide-field transillumination or epifluorescence single point or time-lapse
   * fixed samples
   * confocal microscopy
   * single view dOPM

* assay design
   * #1.5 coverslip bottom
   * organoid wells
   * beads in same gel
   * excel platemap - link to template provided here xxxx

* setting up system checklist 
   * stuff to do hopefully once
       * calibrate the O2 heater
       * calibrate the okolab temperature control
       * calibrate flow rate of water immersion peristaltic pump
       * 
   * stuff to do the day before
       * turn on okolab enclosure #Comment TS: how often do you calibrate it?#
       * turn on gas #Comment TS: What is the reason for this? If there are no cells I don't need CO2. The space that actually receives CO2 is tiny, so it should be filled quite quickly after entering the cells#
       * turn on all hardware - except lasers & water immersion
       * check hard disk space     
   * stuff to do on the day 
       * turn on lasers & water immersion #Comment TS: any recommendation on the minimum time the lasers need to be on before starting?#
* acquisition recipe summary
   * prefind organoids
       * think about using widefield transillumination or epifluorescence. The former works well and is fast and gentle.
       * we normally do 20x
       * relies on perfect focus scanning z-stack from coverslip upwards into sample to roughly 200um - well within working distance of 60x objective
       * so find the coverslip sample interface by looking at the bead well with 20x objective (has to be same lens as used for prefind script), then find PFS offset needed to focus on that location by clicking the green arrow next to the PFS button. Note the PFS offset value and put it into the prefind JOBS script when prompted. Now the prefind will scan the wells relative to the coverslip. Without this the prefind will not work as intended and you will get unexpected results
       * run the prefind JOBS script with  #Comment TS: incomplete sentence#
       * stitch the prefind data #Comment TS: information on how to do it# 
       * turn on the grid view on the stitched data Comment TS: information on how to do it
       * manually accumulated position list into the ND-acquisition tab in NIS-elements
       * save the lists per well
       * concatenate the lists into single list for entire plate Question TS: Why is this better than saving all the points into the same list?
used for dOPM
   * setting up 60x water immersion correction collar #Comment TS: more information here would be nice# 
   * setting up light-sheet co-alignment with dOPM image plane #Comment TS: more information here would be nice#
   * adjusting focus on prefind list
   * starting acquisition
* shutting down checklist

#Comments TS: 
Point missing: Acquire beads and fuse data to test the workflow
Specific information if the step is done with OPM and EPI (to make it fool-proof;-)
Links to the Github repo where the scripts are located (so that we know which scripts you mean in the respective points)#

# quick summary of what we do

## summary
* assay design
   * #1.5 coverslip bottom
   * organoid wells
   * beads in same gel
   * excel platemap - link to template provided here xxxx

* setting up system checklist 
   * stuff to do the day before
       * turn on okolab enclosure
       * turn on gas
       * turn on all hardware - except lasers & water immersion
       * check hard disk space     
   * stuff to do on the day
       * turn on lasers & water immersion
* acquisition recipe summary
   * prefind organoids
       * think about using widefield transillumination or epifluorescence. The former works well and is fast and gentle.
       * we normally do 20x
       * relies on perfect focus scanning z-stack from coverslip upwards into sample to roughly 200um - well within working distance of 60x objective
       * so find the coverslip sample interface by looking at the bead well with 20x objective (has to be same lens as used for prefind script), then find PFS offset needed to focus on that location by clicking the green arrow next to the PFS button. Note the PFS offset value and put it into the prefind JOBS script when prompted. Now the prefind will scan the wells relative to the coverslip. Without this the prefind will not work as intended and you will get unexpected results
       * run the prefind JOBS script with  
       * stitch the prefind data
       * turn on the grid view on the stitched data
       * manually accumulated position list into the ND-acquisition tab in NIS-elements
       * save the lists per well
       * concatenate the lists into single list for entire plate
used for dOPM
   * setting up 60x water immersion correction collar
   * setting up light-sheet co-alignment with dOPM image plane
   * adjusting focus on prefind list
   * starting acquisition
* shutting down checklist

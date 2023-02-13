# Collection of notes
Before any of these experiments [ensure system is aligned](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Routine-Optical-Alignment).

For these experiments you'll need [fluorescent beads embedded in agarose](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Test-Samples). 

Beads need to be on the scale of the [point spread function (PSF) of the microscope](https://github.com/FLIMinator/Mach3_dOPM_Manual/wiki/Measuring-dOPM-optical-performance#PSF-theory).

## Measuring spatial resolution

Image a sparse bead sample with dOPM. For spatial resolution [100 nm TetraSpeck beads](https://www.thermofisher.com/order/catalog/product/T7279?SID=srch-hj-T7279) are suitable balance between brightness and size.

Use code to extract line profiles from isolated bead volumes. Compare measured line profiles with theoretical values.

## Measuring optical collection efficiency

Image a sparse bead sample with dOPM using epi-illumination rather than light-sheet illumination an empty filter position in the dOPM filter wheel. 

Image a target bead with dOPM camera then image the same bead with the wide-field camera under the same epi-illumination setting i.e. same illumination power, same exposure time, camera binning, filter cube in microscope lower turret.

For minimal bleaching [200 nm TetraSpeck beads](https://www.thermofisher.com/order/catalog/product/T7280?SID=srch-hj-T7280) are suitable balance between brightness and size.

Use code to measure the integrated signal from isolated bead volumes. Compare integrated signal between left and right hand cameras per bead.

## PSF Theory

Theoretical FWHM:
   * NA
   * wavelength
   * refractive index

Theoretical collection efficiency:
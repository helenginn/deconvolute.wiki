Here is a list of commands used in deconvolute in their entirety with descriptions of their uses.

=== Pointers to files and labels ===

* **TWINNED_MTZ** - name of twinned MTZ file for detwinning
* **NCS_DEFINITIONS_FILE** - name of NCS matrix operator-containing file
* **SPACE_GROUP** - space group of the untwinned space group
* **LABIN_AMPLITUDES** - label for amplitudes in starting MTZ file, default "F"
* **LABIN_SIGMAS** - label for amplitudes in starting MTZ file, default "SIGF"
* **LABIN_PHASES** - label for phases in starting MTZ file, default "PHIC"
* **LABOUT_CALC_AMPLITUDES** - label for outputted calculated amplitudes, default "FC"

=== Crystal structure parameters ===

* **UNIT_CELL** - unit cell dimensions of the crystal
* **POINT_GROUP** - point group of the untwinned space group
* **LOW_RESOLUTION** - lowest resolution reflection to be included in Fast Fourier Transform
* **HIGH_RESOLUTION** - highest resolution reflection to be included in Fast Fourier Transform
* **GRIDDING** - gridding to be chosen for Fast Fourier Transform: should be numbers with many factors which divide the unit cell to give a gridding at voxels of approximately one third of the high resolution value.

=== GAP commands ===

* **WANG_ENVELOPE_OUTPUT** - name of Wang envelope (default wang.env)
* **ORIGIN_IN_UNIT_CELL** - origin of the virus in the unit cell (default: 0, 0, 0)
* **VIRION_GENEROUS_DIAMETER** - comfortably 10-20 Å higher than the real diameter of the virus for initial cut
* **VIRION_INNER_DIAMETER** - inner diameter of virus below which should be set to solvent
* **VIRION_OUTER_DIAMETER** - outer value of virus beyond which should be set to solvent

* **TEMP_AVERAGE_MAP** - name of average MAP file on each output (default temp_ave.map)
* **TEMP_AVERAGE_MTZ** - name of average MTZ file on each output (default temp_ave.mtz)
* **TEMP_AVERAGE_SORTED_MTZ** - name of sorted average MTZ file on each output (default temp_sorted_ave.mtz)
* **TEMP_FSMELT_MTZ** - name of temporary fsmelt MTZ file on each output (default temp_fsmelt.mtz)

== Deconvolution commands ==

* **MAXIMUM_CYCLES** - which cycle to finish deconvolution on, default 10
* **2_FOBS_MINUS_FC** - when switched to ON, write singlets out as 2Fo-Fc on final cycle (default ON).
* **SKIP_FIRST_CYCLE** - if temp_fsmelt.mtz file is already available, skip the first GAP cycle and proceed to detwin. Default OFF.

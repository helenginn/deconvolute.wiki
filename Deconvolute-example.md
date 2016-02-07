In the directory <code>deconvolute/examples/fmdv</code> there are:

* Initial amplitudes for a twinned foot-and-mouth disease virus (class O1M) data set, processed in I432 and expanded to I23 with molecular replacement phases from O1BFS coordinates.
* An example NCS file which shows five rotation matrices relating each of the monomers of the NCS pentamer to one another in the O1M crystal structure.
* An input file which links these two, along with information about the virus size, for input into the program.

==== Deconvolute input file ====

The example input file is called <code>o1m_deconvolute.txt</code> and contains these lines:

<pre>
TWINNED_MTZ phases_expanded_wt.mtz

# fft parameters
POINT_GROUP 23
HIGH_RESOLUTION 2.9
LOW_RESOLUTION 50
MAXIMUM_CYCLES 20

# gap envelope parameters
ORIGIN_IN_UNIT_CELL 0 0 0
VIRION_GENEROUS_DIAMETER 340.0
VIRION_OUTER_DIAMETER 300.0
VIRION_INNER_DIAMETER 220.0
NCS_DEFINITIONS_FILE o1m_ncs.txt

# other
</pre>

To execute the commands in the input file, execute deconvolute and specify the input file:

<pre>
deconvolute -i o1m_deconvolute.txt
</pre>

This will take approximately 15-30 minutes to execute in total.
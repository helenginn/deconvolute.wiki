The software package _deconvolute_ is software written and released to provide the functionality of a deconvolution algorithm to detwin perfectly twinned data sets with certain types of rotational NCS, as described in Lea & Stuart, Acta Crystallographica D 1995, and republished in an (as yet unpublished) accompanying paper.

To check out the repository and enter it, type in the parent directory of your chosen installation area

<pre>
git clone https://github.com/helenginn/deconvolute.git
cd deconvolute
</pre>

To configure the code **with user privileges**,

<pre>
./configure
</pre>

To configure the code **without user privileges**,

<pre>
./configure --prefix=/path/to/username/installation/directory
</pre>

And then compile and install the program.

<pre>
make
make install
</pre>

Ensure that the directory containing the executable is on your <code>$PATH</code> environment variable. Check the program runs with this output:

<pre>
$ deconvolute 
********************
* DECONVOLUTE V1.0 *
********************

arguments: -i <input_script>
</pre>

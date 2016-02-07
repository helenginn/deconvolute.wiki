The following instructions walk through the user through the installation of deconvolute. Ensure that the ccp4 package is already installed and available on the command line. To check out the deconvolute repository, type in the parent directory of your chosen installation area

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

# Required packages/libraries

* numpy (what version? 1.9 or later?)
* astropy (At least v 1.2)
 * http://github.com/astropy/astropy
 * Note that astropy now contains ERFA bindings, so we do not need to install it separately.
* jplephem (At leaset v 2.5)
 * https://pypi.python.org/pypi/jplephem
* PINT does not require PySPICE any more. 
 * <del>PySPICE (Python interface to [JPL Spice Toolkit](http://naif.jpl.nasa.gov/naif/toolkit.html))
 * <del>http://github.com/rca/PySPICE
 * <del>If you have problems with the above "official" version, try this one: http://github.com/drbitboy/PySPICE.git
* TEMPO (currently required for access to clock correction files)
 * http://tempo.sourceforge.net

# Additional packages/libraries for developers

* pylint
* nosetests
* sphinx
* coverage
* TEMPO
* tempo2
* tempo_utils
 * https://github.com/demorest/tempo_utils

# Installation

Currently, the installation for development is done in place, with the following command:

`python setup.py build_ext --inplace`

# Data files

PINT requires detailed ephemerides for the Solar System motion and for the Earth's rotation. Files containing this information can be automatically downloaded using datafiles/download_data.sh; the total volume is a few hundred megabytes. PINT also requires observatory clock correction data; these are currently read from the clock correction database of an installed copy of TEMPO (which it locates using the TEMPO environment variable; see below).

# Environment variables

In order to locate its data files, PINT allows an environment variable named PINT be set to the location of the PINT distribution; in particular, it will look for its data files in $PINT/datafiles. If this is not set it will look in a directory near the directory containing the source code. PINT also requires access to clock correction files, which it looks for in $TEMPO/clock.
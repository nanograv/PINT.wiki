# Required packages/libraries

* Python 2.7 or later, or 3.5 or later

* To get the prerequisites, you can do the following:
 * `pip install numpy scipy astropy pytest jplephem`
* or install the following manually:
 * numpy (1.9 or later) http://www.numpy.org
 * astropy (1.2 or later) http://github.com/astropy/astropy
 * jplephem (2.5 or later) https://pypi.python.org/pypi/jplephem

* TEMPO (currently required for access to clock correction files)
 * http://tempo.sourceforge.net

# Additional packages/libraries for developers

* pylint
* nosetests
* sphinx
* coverage
* tempo2
* tempo_utils
 * https://github.com/demorest/tempo_utils

# Installation

Currently, the installation for development is done in place, with the following command:

`python setup.py build_ext --inplace`

# Data files

PINT requires detailed ephemerides for the Solar System motion and for the Earth's rotation. Files containing this information can be automatically downloaded using datafiles/download_data.sh; the total volume is a few hundred megabytes. PINT also requires observatory clock correction data; these are currently read from the clock correction database of an installed copy of TEMPO (which it locates using the TEMPO environment variable; see below).
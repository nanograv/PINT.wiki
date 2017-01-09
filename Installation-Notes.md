# Required packages/libraries

* Python 2.7 or later, or 3.5 or later

* To get the prerequisites, you can do the following (or the equivalent for your package manager):
 * PIP: `pip install numpy scipy astropy jplephem nose astropy-helpers`
 * MacPorts: `port install py27-numpy py27-scipy py27-astropy py27-nose py27-cython` (and install jplephem and astropy_helpers manually)
* or install the following manually:
 * numpy (1.9 or later) http://www.numpy.org
 * astropy (1.3 or later) http://github.com/astropy/astropy (Note that PINT versions 0.5.1 and earlier only require astropy 1.2)
 * jplephem (2.5 or later) https://pypi.python.org/pypi/jplephem
 * astropy_helpers https://pypi.org/project/astropy-helpers/

* TEMPO (currently required for access to clock correction files)
 * http://tempo.sourceforge.net

# Additional useful packages/libraries for developers

* sphinx (to build the documentation)
* cython (to build the C routines, should not be needed by users since the C code is in the repo)
* coverage
* tempo2
* tempo_utils
 * https://github.com/demorest/tempo_utils

# Installation

There are multiple ways to install PINT. Normal users should just use the following command to install PINT for their own use (remove --user if you want to install in your systemwide python site-packages):

`python setup.py install --user`

or, if you prefer using pip:

`pip install . --user`

Developers may want to build PINT in place, so they can see the effect of changes without having to re-install. In this case they will need to make sure that the top level directory (e.g. PINT) and PINT/pint are in their PYTHONPATH environment variable:

`python setup.py build_ext --inplace`

For csh/tcsh:
`setenv PYTHONPATH ${cwd}:${cwd}/pint:$PYTHONPATH`

_Important Note_: If you install pint with setup.py install, this does *not* build the package in your local directory. So, if you then try to run pint from that directory you will get the *local* version, which will not be complete (unless you have also done the --inplace build as described above).  So, if you get errors about not finding str2ld, that is likely the cause. In that case, either cd to a different directory so your "import pint" commands get the installed version, or do the --inplace build as well.

# Data files

PINT requires detailed ephemerides for the Solar System motion and for the Earth's rotation. Files containing this information can be automatically downloaded by setup.py; the total volume is a few hundred megabytes. On installation, the data files are copied into the install directory, so you end up with two copies. 

PINT also requires observatory clock correction data; these are currently read from the clock correction database of an installed copy of TEMPO (which it locates using the TEMPO environment variable; see below).

# Running Tests

After installing, to test your installed version:
```
cd tests
./run-tests.sh
```

Or, if you want to test the local copy in-place, be in the top level directory:

```
./run-tests-local.sh
```

# Build the documentation

The following commands will build HTML and PDF versions of the documentation:

```
cd doc
make html
make latexpdf
```
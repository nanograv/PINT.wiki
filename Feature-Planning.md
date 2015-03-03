* Set up auto-download of PySPICE into the PINT directory to make it as easy to install as possible and remove the need to put the absolute path the PySPICE in the setup.py
 * An alternative is to explore the [jplephem](https://github.com/brandon-rhodes/python-jplephem) package as an alternative to PySPICE

* (PaulD) Look at refactoring the TOAs class to more cleanly separate things like reading files and applying clock corrections from the core table of TOAs.

* Add capability to generate TEMPO-style polyco.dat files

* (paulr) Add capability to make TOAs from photon data (e.g. from Fermi or X-ray telescopes)
 * Need to decide what TOA.obs should be in this case.  And, each TOA will now have its now 6-vector of posvels
 * The TOAs class needs to be able to be instantiated from a list of TOA objects

* Bugs to fix
 * On a Mac, reading a TOAs pickle file fails.  Fix this and add a test to the test suite.  All other tests that read TOAs should disable using the pickle file.
 * When loading a binary timing model from a par file, it gives a warning about 'BINARY BT' not being recognized.
 * When evaluating a model at a TOA that is at the Barycenter observatory, not all parameters should be evaluated (e.g. SolarSystemShapiro).
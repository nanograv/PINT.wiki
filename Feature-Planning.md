* Add capability to generate TEMPO-style polyco.dat files

* (paulr) Add capability to make TOAs from photon data (e.g. from Fermi or X-ray telescopes)
 * Need to decide what TOA.obs should be in this case.  And, each TOA will now have its now 6-vector of posvels
 * The TOAs class needs to be able to be instantiated from a list of TOA objects

* Bugs to fix
 * When loading a binary timing model from a par file, it gives a warning about 'BINARY BT' not being recognized.
 * When evaluating a model at a TOA that is at the Barycenter observatory, not all parameters should be evaluated (e.g. SolarSystemShapiro).
* Emphasis on modularity
* Well defined interface
* Mostly written in python
* Heavy use of well-debugged libraries
 * JPL SPICE
 * astropy, including use of quantities with units throughout the code
 * ERFA (i.e. "freed" version of SOFA, now part of astropy)
 * optimization libraries (scipy, pyMinuit, emcee)
* GUI will not be required
* Strong isolation of parts needing extended precision
* Full use of docstrings
* Self-describing objects
* Effective use of the Python standard library (i.e. text reading, parsing, simple DB, binary search, etc)
* Backwards compatible with TEMPO
* Code independence from TEMPO and TEMPO2
* Use of defined constants
* Unit tests
* Explicit references to literature for equations in the code, wherever possible
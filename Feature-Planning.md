I moved the planned features and bugs that were listed here to the [issue tracker](https://github.com/nanograv/PINT/issues).

* Bugs to fix
 * On a Mac, reading a TOAs pickle file fails.  Fix this and add a test to the test suite.  All other tests that read TOAs should disable using the pickle file.
 * When loading a binary timing model from a par file, it gives a warning about 'BINARY BT' not being recognized.
 * When evaluating a model at a TOA that is at the Barycenter observatory, not all parameters should be evaluated (e.g. SolarSystemShapiro).
This page is to use in brainstorming how to handle control parameters in PINT.  These are things in .tim files that are not just TOAs, and things in .par files that are not actual parameters of the fit.  These tend to break some of the nice modularity that PINT espouses, so we need to come up with a good way to handle them that is both clean and as backwards compatible as possible.  To begin, let's document the control parameters that might need to be supported and split them up by how they are handled:

* Timing Parameters in .tim files
 * JUMP

* Parameters in the .tim file that affect the fitter
 * MODE

* Parameters that affect TOAs in .tim files.  These affect only TOAs and do not need to be considered by the model or fitter.
 * EQUAD
 * EFAC
 * EMIN
 * EMAX

* Parameters in the .par file that are really just informational output
 * START/FINISH (if they don't have a '1' appended)

* Parameters in the .par file that affect the operation of the fitter
 * NITS
 * RNAMP
 * START/FINISH (if they are activated with a '1' appended)

PINT may want to have a new format for writing out models that is not backward-compatible with TEMPO/Tempo2 par files. The idea of this page is to brainstorm features that such a format should have.  **Please add your thoughts!**

* Par file parameters should be actual values, not scaled by 1E-12 (e.g. for PBDOT and EDOT). Or, at a minimum, there should be a way to tell that parameters are being scaled in this par file.
* (@paulray) I think it should be human-readable and editable, like a par file, not a pickle file
* (@paulray) All parameters should be able to have units specified, not just values (should this be *required*?)
* (@paulray) Priors should be able to be specified on parameters
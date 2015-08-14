An observatory that is at fixed geocentric coordinates and has a master clock that can be related to UTC via a simple clock correction file can just be added to datafiles/observatories.txt and used.  There are several observatories that are handled as special cases in the code:
* Barycenter

    The location assigned to each TOA is 0,0,0 is the solar system barycentric frame.  The time must be specified as MJD(TDB) and the TOA() object ignores the 'scale' argument, forcing it to be 'tdb'. No clock corrections are applied.  It is assumed that the solar system geometric delays have already been applied and so solar system Romer and Shapiro delays will not be applied to these TOAs.  I am currently not sure if all Barycenter TOAs need to be at infinite frequency or if normal DM delays will work with them.  This should be checked and this page updated

    _Warning: If we add TCB units as an option for PINT, we need to be careful with Barycentric TOAs. Will each TOA have to specify if it was in TDB or TCB? Since most (all?) external barycentering codes produce TDB, clearly that should continue to be the default._

* Geocenter

* Spacecraft
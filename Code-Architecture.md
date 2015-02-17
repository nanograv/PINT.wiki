# Treatment of Times



# Classes for TOAs

Individual arrival times are represented by a `TOA` object, while a collection of them are represented by the `TOAs` object.  `TOA` objects are generally only transitory, since most of the useful functionality for computing with TOAs is implements in the collective `TOAs` class

## TOA Class

The `TOA` class represents a single time of arrival.  It has the following instance variables
* `mjd` This is an [astropy.time](http://docs.astropy.org/en/stable/time/index.html) object representing the arrival time. It is generally the UTC time recorded by an observatory clock, but can be in a different time system in certain cases (such as barycentric arrival times).
* `obs` This is one of the observatory codes specified in `$PINT/datafiles/observatories.txt`. These represent a location in ITRF coordinates and assume an observatory fixed to the rotation Earth.
* `error` This is the uncertainty in the `mjd` in microseconds (SUGGESTION: this should be an astropy quantity with units)
* `freq` This is the observatory-centric frequency of the observed TOA in MHz (SUGGESTION: this should be an astropy quantity with units)
* `flags` This is any number of keyword=value pairs that provided additional metadata for the TOA (e.g. backend=GUPPI, ...)
* (SUGGESTION TOAs should be able to have a position and velocity specified per TOA instead of an observatory. Perhaps this can be implemented as a special `obs` code.)

## TOAs Class

This class represents a collection of TOAs. Rather than do this as a collection of `TOA` objects, the information is kept in an [astropy.Table](http://docs.astropy.org/en/stable/table/index.html) for computational efficiency.  A `TOAs` object can be instantiated from TEMPO/Tempo2 'tim' files or from a previously pickled TOAs object. _(Soon it will also be able to be instantiated from a list of TOA objects, but this is not in the master branch yet)_

The instance variables include:
* `toas` a list of `TOA` objects.  This only exists until the table is created.
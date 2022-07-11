Quick solutions to common tasks (taken from #pint and elsewhere). It's also worth checking [the PINT HOWTOs](https://nanograv-pint.readthedocs.io/en/latest/howto.html#how-tos), particularly as some things that used to be here were moved there.

### Find data files for testing/tutorials
The data files (par and tim) associated with the tutorials and other examples can be located via [`pint.config.examplefile()`](https://nanograv-pint.readthedocs.io/en/latest/_autosummary/pint.config.examplefile.html#pint.config.examplefile) (available via the [`pint.config`](https://nanograv-pint.readthedocs.io/en/latest/_autosummary/pint.config.examplefile.html#pint.config.examplefile) module):
```python
import pint.config
fullfilename = pint.config.examplefile(filename)
```
For example, the file `NGC6440E.par` from the [Time a Pulsar](https://nanograv-pint.readthedocs.io/en/latest/examples/time_a_pulsar.html) notebook can be found via:
```python
import pint
fullfilename = pint.config.examplefile("NGC6440E.par")
```


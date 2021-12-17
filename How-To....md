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

### Load a par file
```python
from pint.models import get_model
m = get_model(parfile)
```

### Load a tim file
```python
from pint.toa import get_TOAs
t = get_TOAs(timfile)
```

### Load a tim and par file together:
```python
m, t = get_model_and_toas(parfile, timfile)
```
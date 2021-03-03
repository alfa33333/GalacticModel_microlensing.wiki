The output files from `run_galmod.py`are pickled files from dynesty result dictionaries, these need to be post-processed to obtain the correct resulting distributions. This can be done as mentioned in dynesty [page](https://dynesty.readthedocs.io/en/latest/quickstart.html#results). 

Alternative, a postprocessing class is provided in the utils.py file which produces the correct plots and extracts the samples as if they were produced by an MCMC chain. 

## Postprocessing class

The basic use of the postprocessing class is as in the following example:
 
```
from utils import Postprocessing

postprocessing = Postprocessing("./output/weighted_bulge_te", "./output/weighted_disk_te")
postprocessing.full_postprocessing()
```

[Home](https://github.com/alfa33333/GalacticModel_microlensing/wiki)
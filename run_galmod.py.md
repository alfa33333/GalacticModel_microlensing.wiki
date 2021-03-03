This is the main script. It runs the galactic model through nested sampling producing a file containing the resulting samples and its weight as an output of dynesty.

There are 4 options that can be passed to the script. The only necessary option is the population, the other 3 are optional.

For the population, the only two options are: 
* bulge
* disc 


To run the script:
`python run_galmod.py bulge` or `python run_galmod.py disc`

This will set the selected sampling population, and the produced results will correspond to that population.

[Home](https://github.com/alfa33333/GalacticModel_microlensing/wiki)
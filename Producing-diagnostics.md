To produce diagnostic plots, you will need to run `run_all_diagnostics.py`. This file will call all of the other files in the package to produce the figures. The files that produce the plots, e.g. `Tully_Fisher.py`, are not meant to be run directly from the command line. Rather, you can change the flags in `Sim_params.txt` and run `run_all_diagnostics.py`. 

The snapshot and group catalog data are assumed to be in hdf5 files with distinct datasets for dark matter, gas, and stars, i.e. "PartType1, PartType0, PartType4". 

The scripts will produce a new plot for each diagnostic, and should all be made wherever you set `plot_dir` to be. 
The most important file for initializing this package for your setup is `[Sim_params.txt](https://github.com/khojonat/Diagnostic-Plots/blob/main/Sim_params.txt)`. This file contains the following:

1. Paths to where your data (snapshots and group catalogs) live and where your plots will be made
2. Which simulation code you're using
3. Flags set to 1 or 0 for which plots you want to make

These should all be set before you run any scripts in the package! Setting a flag to 1 will produce that corresponding plot. Setting a flag to 0 will skip that plot.
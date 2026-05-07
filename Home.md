Welcome to the Diagnostic-Plots wiki!

This package was developed to produce quick diagnostics for hydrodynamic galaxy simulations. These diagnostics include 2d histograms of the dark matter, gas, and stellar content of the galaxy, a star-formation rate history plot, a Kennicut-Schmidt plot, a stellar mass-halo mass plot, and a Tully-Fisher plot. It is currently set up to work with arepo or gizmo snapshots (with fof/subfind catalogs as well), but can in principle be extended to work with other codes.

Before attempting to run anything, you will need to have these packages installed, in addition to numpy and matplotlib:

`pip install h5py`
`pip install astropy`
`pip install six`
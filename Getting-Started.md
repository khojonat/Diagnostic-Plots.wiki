The most important file for initializing this package for your setup is `Sim_params.txt`. This file contains the following:

1. Paths to where your data (snapshots and group catalogs) live and where your plots will be made
2. Which simulation code you're using
3. Internal code units for particle masses and positions
4. Flags set to 1 or 0 for which plots you want to make

These should all be set before you run any scripts in the package! Setting a flag to 1 will produce that corresponding plot. Setting a flag to 0 will skip that plot.

In the `scripts` folder you'll find the main workhorses of the package. Here is a brief explanation of the files therein:

Helpers
1. `helpers.py`: Contains all of the helper functions that the plot producing scripts need, including data loading, halo selecting, reading from a sobol sequence (if used), etc. In more detail, halo selection is either done via a predetermined target halo mass (via e.g. a sobol sequencing) or by specifying in `Sim_params.txt` what mass halo you want to target. This file also contains functions to calculate the rotational properties of the target halo and store them in `sim_data` (see function `compute_rotation_curve_and_save`). Much of the code used in this function was originally written by Alex Garcia (thanks!).

Diagnostic plot producers
1. `Kennicutt_Schmidt.py`: Produces a Kennicutt-Schmidt plot for the target halo. This is done by taking radial bins and calculating the gas surface density and star formation rate density in these bins. Simulation data is compared to observational data.
2. `SFR_history.py`: Produces a plot of the star formation rate history for the target halo, assuming many snapshots exist from the simulation. For arepo, the star formation rate is taken directly from the gas particles, but for gizmo the number of stars with ages less than 500 Myr is taken to be "recent" and this is averaged over time. This is done so the SFR history plots aren't just empty, but the large time span admittedly smooths out the history greatly.
3. `Stellar_Halo_mass.py`: Produces a stellar mass-halo mass plot for the target halo. Observational data and other simulations are plotted for comparison.
4. `Tully_Fisher.py`: Produces a Tully-Fisher relation plot for the target halo. Observational data and other simulations are plotted for comparison.
5. `density_2d.py`: Produces 2d histograms of the dark matter, gas, and stars in the target halo. This is done by plotting a mass-weighted slice through the halo along the x and y directions, without integrating along the z direction, for simplicty.
6. `rotation_curve.py`: Produces a rotation curve plot of the target halo. This is done by summing the mass within a range of radii and assuming that at each radius, $v_{rot} = \frac{GM_{cum}}{r}$. Rotation curves are calculated and plotted for the dark matter, gas, stars, and total mass contributions.

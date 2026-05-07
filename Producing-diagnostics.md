To produce diagnostic plots, you will need to run `run_all_diagnostics.py`. This file will call all of the other files in the package to produce the figures. The files that produce the plots, e.g. `Tully_Fisher.py`, live in the `scripts` folder and are not meant to be run directly from the command line. Rather, you can change the flags in `Sim_params.txt` and run `run_all_diagnostics.py`. 

The snapshot and group catalog data are assumed to be in hdf5 files with distinct datasets for dark matter, gas, and stars, i.e. "PartType1, PartType0, PartType4". Many of the diagnostic plots, e.g. stellar mass-halo mass relation, require that the FOF (Friends-Of-Friends) halo finder has been run on your snapshot data.

The scripts will produce a new plot for each diagnostic, and should all be made wherever you set `plot_dir` to be in the `Sim_params.txt` file. 

Here are some examples of what these plots might look like:

1. Kennicutt_Schmidt.py: 
<img width="590" height="590" alt="Kennicutt_Schmidt_run24" src="https://github.com/user-attachments/assets/456c14da-fa95-4bf3-8b30-493d8ab21990" />

2. SFR_history.py: 
<img width="690" height="490" alt="SFR_history_run24" src="https://github.com/user-attachments/assets/29e6925a-de5a-40d8-9138-e81e3e3fd101" />

3. Stellar_Halo_mass.py: 
<img width="696" height="534" alt="Run_24_Halo_Stellar_mass_alt" src="https://github.com/user-attachments/assets/b1f3974d-e9ea-45ec-9681-4b853172f74e" />

4. Tully_Fisher.py: 
<img width="590" height="590" alt="FIRE2_MW_run24_TF" src="https://github.com/user-attachments/assets/4db83386-3ea3-4de4-9daf-82a3799b431b" />

5. density_2d.py: 
Dark Matter: <img width="590" height="429" alt="FIRE2_MW_run24_dm_density" src="https://github.com/user-attachments/assets/fed4720a-9fc5-4dc2-9975-7c8d70f8c6ef" />
Gas: <img width="590" height="418" alt="FIRE2_MW_run24_gas_density" src="https://github.com/user-attachments/assets/d25ed08a-6af6-48d0-8a94-4702ecd3fe15" />
Stars: <img width="590" height="453" alt="FIRE2_MW_run24_stellar_density" src="https://github.com/user-attachments/assets/e4d288f2-854b-4e99-b2f8-dcf979df9d00" />

6. rotation_curve.py: 
<img width="790" height="590" alt="FIRE2_MW_run24_rotation_curve2" src="https://github.com/user-attachments/assets/5e71a0e4-a2e9-470d-9532-bcaea26dface" />

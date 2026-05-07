To produce diagnostic plots, you will need to run `python run_all_diagnostics.py [data_dir] [snap_num]` from the command line. This file will call all of the other files in the package to produce the figures. The `[data_dir]` directory is assumed to lie directly beneath the `snapshot_base` and `fof_sub_base` paths set in `Sim_params.txt`. The files that produce the plots, e.g. `Tully_Fisher.py`, live in the `scripts` folder and are not meant to be run directly from the command line. Rather, you can change the flags in `Sim_params.txt` and run `run_all_diagnostics.py`. 

The snapshot and group catalog data are assumed to be in hdf5 files with distinct datasets for dark matter, gas, and stars, i.e. "PartType1, PartType0, PartType4". Many of the diagnostic plots, e.g. stellar mass-halo mass relation, require that the FOF (Friends-Of-Friends) halo finder has been run on your snapshot data.

The scripts will produce a new plot for each diagnostic, and should all be made wherever you set `plot_dir` to be in the `Sim_params.txt` file. 

Here are some examples of what these plots might look like:

1. Kennicutt_Schmidt.py: 
<img width="590" height="590" alt="Kennicutt_Schmidt_run_24" src="https://github.com/user-attachments/assets/7b91a149-906c-4a72-bb94-4be8a0b28394" />

2. SFR_history.py: 
<img width="690" height="490" alt="SFR_history_run_24" src="https://github.com/user-attachments/assets/b5b5d28a-fcc6-423b-bcd5-df57fc044c33" />

3. Stellar_Halo_mass.py: 
<img width="696" height="534" alt="Halo_Stellar_mass_run_24" src="https://github.com/user-attachments/assets/10a57b08-d934-4b00-a49f-9964844d9239" />

4. Tully_Fisher.py: 
<img width="590" height="590" alt="run_24_TullyFisher" src="https://github.com/user-attachments/assets/c859d1ec-2e1d-46c1-85ee-0ce36ba3b1f0" />

5. density_2d.py: 

<img width="590" height="421" alt="FIRE2_MW_run_24_dm_density" src="https://github.com/user-attachments/assets/62897a99-6e31-4834-b197-9a9e7ef21fd2" />

<img width="590" height="362" alt="FIRE2_MW_run_24_gas_density" src="https://github.com/user-attachments/assets/de9127fb-000c-4208-bc09-9a5bcb8845cf" />

<img width="590" height="456" alt="FIRE2_MW_run_24_stellar_density" src="https://github.com/user-attachments/assets/f4504e5c-d6b6-424d-b985-2a3b5fe40aaa" />

6. rotation_curve.py: 
<img width="790" height="590" alt="rotation_curve2_run_24" src="https://github.com/user-attachments/assets/459431ba-ac64-40a1-88ef-461610425eab" />

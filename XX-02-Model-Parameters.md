Parameters that configure the model

# parameters/default.py
The file stores the data in forms of dictionary. In includes some basic parameter setting and the location of the detailed parameter files. Basically, we could find all the simulator execution parameters and the locations of parameter file of different modules of the simulation model (Infection / Agent / Evacuation / etc.).

# config/infection
As described in `default.py`, there are two files that have been used.
1. `condition_infection.csv`: describe the states for a specific disease (SEIR)
2. `covid.json`: specific information and parameter settings for the disease covid.

# config/behavioral


# config/evacuaion

# config/map

# osm_files
This is the directory that created later.
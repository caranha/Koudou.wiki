Parameters that configure the model

# parameters/default.py
The file stores the data in forms of dictionary. In includes some basic parameter setting and the location of the detailed parameter files. Basically, we could find all the simulator execution parameters and the locations of parameter file of different modules of the simulation model (Infection / Agent / Evacuation / etc.).

# config/infection
As described in `default.py`, there are four files that have been used.
1. `condition_infection.csv`: describe the states for a specific disease (SEIR)
2. `covid.json`: specific information and parameter settings for the disease covid.
3. `behavior/behavior_severe.csv`: there are behavior options for agent to choose, when the agent's disease gets severe.
4. `behavior_symptomatic.csv`: there are behavior options for agent to choose, when the agent's disease gets symptomatic.

# config/behavioral
1. `condition.csv`:
2. `attributes/attribute_basic.csv`:
3. `attributes/attribute_option.csv`:
4. `attributes/attribute_schedule.csv`:
5. `profession.csv`:
6. `/behavior/behavior_normal/csv`:

# config/evacuaion
1. `condition_evac.csv`: 
2. `attributes/attribute_basic_evac.csv`: 
3. `attributes/attribute_option_evac.csv`:
4. `attributes/attribute_updateable.csv`:
5. `behavior/behavior_evacuate.csv`:
6. `behavior/behavior_evacuated.csv`:

# config/map
1. `tsukuba-tu-building-data.csv`:
2. `business.csv`:
3. `evacuation_center.json`:

# osm file and cache
1. `osm_files/TX-To-TU.osm`:
2. `cache/TX-To-TU.pkl`:

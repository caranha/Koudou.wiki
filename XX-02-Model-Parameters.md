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
1. `condition.csv`: Defines an agent's conditions. Includes hunger, health status, evacuation status, etc.
2. `attributes/attribute_basic.csv`: Includes three parameters: walking_speed, eat_out_preference, household_food_stock
3. `attributes/attribute_option.csv`: Includes optional attributes such as symptom, gender, etc.
4. `attributes/attribute_schedule.csv`:
5. `profession.csv`: Defines profession details such as working hours and population date.
6. `/behavior/behavior_normal/csv`: Defines behaviors such as go_to_work, eat_at_home, switch_to_self_isolate, switch_to_evacuation, etc.

# config/evacuation
1. `condition_evac.csv`: 
2. `attributes/attribute_basic_evac.csv`: 
3. `attributes/attribute_option_evac.csv`:
4. `attributes/attribute_updateable.csv`:
5. `behavior/behavior_evacuate.csv`:
6. `behavior/behavior_evacuated.csv`:

# config/map
1. `tsukuba-tu-building-data.csv`: Map building data written using grid. Defines the number of buildings of a type in a area.
2. `business.csv`: Defines working hour of a business type.
3. `evacuation_center.json`: A list of evacuation centers.

# osm file and cache
1. `osm_files/TX-To-TU.osm`: The OSM map data.
2. `cache/TX-To-TU.pkl`: The cache made from previously run simulation.

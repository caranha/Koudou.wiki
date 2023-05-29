# How to run the simulator
### Set up environment
```
git clone -b ALIFE_2023 https://github.com/caranha/Koudou.git
cd Koudou
pip install -r requirements.txt
``` 
### Deploy Map .osm file
Download the .osm file for the tsukuba area and place it on: osm_files/Tx-To-TU.osm
- To download the file go to: https://www.openstreetmap.org/export and set the following coordinates:
  - minlat="36.0777000"
  - minlon="140.0921000" 
  - maxlat="36.1217000"
  - maxlon="140.1201000"
- Or download using the API req:
        https://www.openstreetmap.org/api/0.6/map?bbox=140.0921%2C36.0777%2C140.1201%2C36.1217

### Modify the config files
All the files from config directory are configurable, you can freely change the parameter to a desirable situation.

### Run the simulation
`-s`: seed for random number generator. It can help with the reproducibility of the results. If not specified, the
default seed is 1111.
`-p`: some default settings are stored in default.py.
```
python main.py -p parameters/default.py -s 1111
```

# Outputs of the simulator and what they mean


# How to observe the run
Please refer to the log file.

# How to change parameters

The configuration file enables the user to adapt the simulation to ones need, as listed below. The input file should, however, not be overlooked, as it summarizes all simulation input data and especially enables a sensitivity analysis of a number of parameters. This file and the sensitivity parameters will be discussed in seperate Wiki entries each.

* To simplify the simulation during coding (speeding up the calculations), **coding_process** can be set to True, shortening the analyzed time frame (_time_start_, _time_end_, _frequency_) and disabling white noise (not coded jet neither for irradiation nor for demand, set in input file with _white_noise_demand_, _white_noise_weather_). 
    jjj
* Enabling / disabling supply shortage at the project site with **allow_shortage**, especially important when including noise. The maximal share of demand not supplied (shortage) and variable costs can be defined in input_values.py.

* Checking all operational modes (cases) to be analyzed in **simulated_cases**

* If **setting_batch_capacity** is True, then the results of the OEM will be processed in regard to batch capacity sizes. The batch capacities for system components (PV, storage, genset) are defined with _round_to_batch_. The values are always round up to the next batch size (also meaning that an OEM result of 15 kW will be 15kW+batch capacity).

* Defining, whether or not input files are to be used for weather (not jet functional) and demand with **use_input_file_demand** and **use_input_file_weather**. If enabled, the file path should be specified with _input_file_demand_ and _input_file_weather_. For the demand input file, the unit of the data in the .csv file has to be specified (_unit_of_input_file_ Wh/kWh) to normalized the values in regards to the energy system, which performs calculations based on kWh.

* If no input files are used for demand and weather, the calculated demand and irradiation series can be saved by enabling **write_demand_to_file**, **write_demand_to_file**. The output folder and file prefix (**output_folder** and **output_file**) is defined further below. Notice, that all oemof simulation results are saved in the output folder. The files can be quite numerous, if a sensitivity analysis is performed, but each file is named explicitly after the sensitivity parameters used to generate the results. The details of the simulated case can be displayed with **print_simulation_experiment**

* During simulation, a number of graphs can be generated (**display_graphs_solar**, **display_graphs_demand**, **display_graphs_simulation**) and simulation results printed in the command line (**print_simulation_meta**, **print_simulation_main**, **print_simulation_invest**). If the performed simulation includes a sensitivity analysis, it is advisable to disable all these functions.
 
* The lp file of the energy system analysis with oemof can be saved as well (**setting_lp_file**). When debugging, one should set **debug** to True and limit the analysed timesteps (**coding_process** or even less (ie. 3) timesteps).

* In general, the solver of oemof is set to cbc (**solver**). The solver output is not shown (**solver_verbose**). 


coding_process              = True  # Defines timeframe and noise (see below)

# oemof simulation
allow_shortage              = False  # Allow supply shortage, details given below
setting_batch_capacity      = True

# simulated cases:
simulated_cases = {
    'mg_fixed': True, # dispatch with base oem capacities
    'buyoff': False,
    'parallel': False,
    'adapted': False,
    'oem_interconnected': False,
    'backupgrid': False,
    'buysell': False,
    'mg_oem': False
}

####### ----------------- Settings for files------------------- #######
# Input (files)
use_input_file_demand       = True
use_input_file_weather      = False
# Outputs
write_demand_to_file = False
write_weather_to_file = False
if use_input_file_demand == True: write_demand_to_file = False
if use_input_file_weather == True: write_weather_to_file = False

# Output file paths
output_folder='./simulation_results'
output_file='results'

# display results and graphs
setting_lp_file             = True  # save lp file of oemof simulation
display_graphs_solar        = False
display_graphs_demand       = False
display_graphs_simulation   = True
print_simulation_meta       = False  # print information on opimization
print_simulation_main       = False  # print accumulated flows over electricity bus
print_simulation_invest     = False  # print investment results
print_simulation_experiment = False  # Print data on experiment run (sensitivity analysis)

####### ----------------- Oemof simulation settings ------------------- #######
# Define solver
solver = 'cbc'
solver_verbose = False  # show/hide solver output

# Debugging
debug = True  # Set number_of_timesteps to 3 to get a readable lp-file.

####### ----------------- Input data for settings  ------------------- #######

# Simulation timeframe
if coding_process == True:
    evaluated_days          =  1 # not used to redifine time_start/end! manual!
    time_start              = pd.to_datetime('2018-07-07 0:00', format='%Y-%m-%d %H:%M')
    time_end                = pd.to_datetime('2018-07-07 23:00', format='%Y-%m-%d %H:%M')
    time_frequency          = 'H'
    white_noise_demand      = 0 # Percent
    white_noise_irradiation = 0 # Percent

else:
    time_start              = pd.to_datetime('2018-01-01 0:00', format='%Y-%m-%d %H:%M')
    time_end                = pd.to_datetime('2018-12-31 23:00', format='%Y-%m-%d %H:%M')
    time_frequency          = 'H'

#global date_time_index
date_time_index = pd.date_range(start=time_start, end=time_end, freq=time_frequency)
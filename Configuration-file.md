The configuration file enables the user to adapt the simulation to ones need, as listed below. The input file should, however, not be overlooked, as it summarizes all simulation input data and especially enables a sensitivity analysis of a number of parameters. This file and the sensitivity parameters will be discussed in seperate Wiki entries each.

* To simplify the simulation during coding (speeding up the calculations), **coding_process** can be set to True, shortening the analyzed time frame (_time_start_, _time_end_, _frequency_) and disabling white noise (not coded jet neither for irradiation nor for demand, _white_noise_demand_, _white_noise_weather_). 

* Enabling / disabling supply shortage at the project site with **allow_shortage**, especially important when including noise. The maximal share of demand not supplied (shortage) and variable costs can be defined in input_values.py.

* Checking all operational modes (cases) to be analyzed in **simulated_cases**

* If **setting_batch_capacity** is True, then the results of the OEM will be processed in regard to batch capacity sizes. The batch capacities for system components (PV, storage, genset) are defined with _round_to_batch_. The values are always round up to the next batch size (also meaning that an OEM result of 15 kW will be 15kW+batch capacity).

* Defining, whether or not input files are to be used for weather (not jet functional) and demand with **use_input_file_demand** and **use_input_file_weather**. If enabled, the file path should be specified with _input_file_demand_ and _input_file_weather_. For the demand input file, the unit of the data in the .csv file has to be specified (_unit_of_input_file_ Wh/kWh) to normalized the values in regards to the energy system, which performs calculations based on kWh.

* If no input files are used for demand and weather, the calculated demand and irradiation series can be saved by enabling **write_demand_to_file**, **write_demand_to_file**. The output folder and file prefix (**output_folder** and **output_file**) is defined further below. Notice, that all oemof simulation results are saved in the output folder. The files can be quite numerous, if a sensitivity analysis is performed, but each file is named explicitly after the sensitivity parameters used to generate the results. The details of the simulated case can be displayed with **print_simulation_experiment**

* During simulation, a number of graphs can be generated (**display_graphs_solar**, **display_graphs_demand**, **display_graphs_simulation**) and simulation results printed in the command line (**print_simulation_meta**, **print_simulation_main**, **print_simulation_invest**). If the performed simulation includes a sensitivity analysis, it is advisable to disable all these functions.
 
* The lp file of the energy system analysis with oemof can be saved as well (**setting_lp_file**). When debugging, one should set **debug** to True and limit the analysed timesteps (**coding_process** or even less (ie. 3) timesteps).

* In general, the solver of oemof is set to cbc (**solver**). The solver output is not shown (**solver_verbose**). 
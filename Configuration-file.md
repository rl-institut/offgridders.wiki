The configuration file enables the user to adapt the simulation to ones need, as listed below. The input file should, however, not be overlooked, as it summarizes all simulation input data and especially enables a sensitivity analysis of a number of parameters. This file and the sensitivity parameters will be discussed in seperate Wiki entries each.

* To simplify the simulation during coding (speeding up the calculations), **coding_process** can be set to True, shortening the analyzed time frame (_time_start_, _time_end_, _frequency_) and disabling white noise (not coded jet neither for irradiation nor for demand, _white_noise_demand_, _white_noise_weather_). 

* Depreciated setting **settings_fixed_capacities**, still active in the code. Should be replaced by including the capacities calculated by the base case OEM.

* Enabling / disabling supply shortage at the project site with **allow_shortage**, especially important when including noise. Further down, the maximal share of unsupplied load can be defined (_max_share_unsupplied_load_, deprecated, should at least communicate with sensitivity analysis) andvariable costs can be defined _var_costs_unsupplied_load_.

* Checking all operational modes (cases) to be analyzed in **simulated_cases**

* Defining, whether or not input files are to be used for weather (not jet functional) and demand with **use_input_file_demand** and **use_input_file_weather**. If enabled, the file path should be specified with _input_file_demand_ and _input_file_weather_. For the demand input file, the unit of the data in the .csv file has to be specified (_unit_of_input_file_ Wh/kWh) to normalized the values in regards to the energy system, which performs calculations based on kWh.

* If no input files are used for demand and weather, the calculated demand and irradiation series can be saved by enabling **write_demand_to_file**, **write_demand_to_file**. The output folder and file prefix (**output_folder** and **output_file**) is defined further below. Notice, that all oemof simulation results are saved in the output folder. The files can be quite numberous, if a sensitivity analysis is performed, but each file is named explicitly after the sensitivity parameters used to generate the results.

* During simulation, a number of graphs can be generated (**display_graphs_solar**, **display_graphs_demand**, **display_graphs_simulation**) and simulation results printed in the command line (**print_simulation_meta**, **print_simulation_main**). If the performed simulation includes a sensitivity analysis, it is advisable to disable all these functions.
 
* The lp file of the energy system analysis with oemof can be saved as well (**setting_lp_file*). When debugging, one should set **debug** to True and limit the analysed timesteps (**coding_process** or even less (ie. 3) timesteps).

* In general, the solver of oemof is set to cbc (**solver**). The solver output is not shown (**solver_verbose**). 
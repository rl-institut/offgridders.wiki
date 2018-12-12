**updates neccessary!!**

# Main script

The script **main_tool.py** is the central script to the micro grid simulation tool. Input data is pre-processed here, pv generation and demand read from file or estimated. The loop of the sensitivity analysis is included here, looping over all cases defined in the configuration file.

# General

Multiple files pre-process input data, set the environment for the simulation or provide repeatedly used functions.

## config.py

Defines all settings for the simulation, including output and timeframe. 

## demand_profile.py

Estimates the demand of a set of households with annual demand. IS CURRENTLY REPLACED BY READING AN INPUT FILE.

## pvlib_scripts.py

Provides two means to estimate the pv generation per kWp:
1. Based on location, module, inverter and pvlib
2. From file

## README.md

Includes a rough overview over all files and shows a timeline of the coding process.

## sensitivity.py

Generates a set of experiments that represent all possible combinations of the sensitivity parameters defined in the input file.

## general_functions.py

Generates list of analyzed cases, performs economic evaluation of input data, includes multiple "helper" functions for the script.

## input_values.py

Lists all input data in two dictionaries: sensitivity_bounds (interval) and sensitivity_constants (constants).

# Related to oemof-simulation

The multitude of oemof simulations is sped up by defining specific libraries.

## oemof_generatemodel.py

Defines all oemof buses and components.

## oemof_general.py

Defines actions with the buses (adding, simulating the model)

## cases.py

Utilizes above functions to build case-specific oemof-models.

# Not utilized

## api_renewablesninjas.py

For fetching data from renewablesninjas

## national_grid.py

For blackouts and grid availability


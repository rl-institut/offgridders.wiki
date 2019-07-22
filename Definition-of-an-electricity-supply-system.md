# General tool structure

The electricity supply system can be defined de-/activating a number of available system components in the input template excel file. The technical specifications used can be defined in this input file and  can also undergo a sensitivity analysis. The input data to be provided includes: 

* Demand profiles for multiple project  project site  
* Weather data (irradiation, wind speed, temperature) of a project site 
* Technical specifications of fossil-fuelled generator, PV, wind and storage
* Costs of fossil-fuelled generator, PV and storage

The input data is then pre-processed, e.g. the specific CAPEX and OPEX of each asset are calculated. If necessary, a randomized blackout profile is generated. From this, the tool defines the electricity system model using oemof and optimizes it for each of the sensitivity experiments. The results are evaluated, calculating main performance indicators (supply reliability, Levelized Costs of Electricity (LCOE), renewable share)) and generating automated graphs of the electricity flows within the system. 

The simulation tool outline is provided with the graph below:

![Flowchart of the micro grid simulation tool](https://github.com/smartie2076/simulator_grid-connected_micro_grid/blob/master/github_wiki/mg_tool_overview.png)



![Energy system flowchart - bus, flows, objects](https://github.com/smartie2076/simulator_grid-connected_micro_grid/blob/master/github_wiki/energysystem.jpg)


# Electricity supply system components

![Electricity supply system, almost all assets can be de-activated](https://github.com/smartie2076/simulator_grid-connected_micro_grid/blob/master/github_wiki/oemof_diagram_ac_dc_bus.jpg)

# Simulation of components

## Fossil-fuelled generators

## PV panels

## Storage
![Flowchart of the micro grid simulation tool](https://github.com/smartie2076/simulator_grid-connected_micro_grid/blob/master/github_wiki/mg_tool_overview.png)

![Electricity supply system, almost all assets can be de-activated](https://github.com/smartie2076/simulator_grid-connected_micro_grid/blob/master/github_wiki/oemof_diagram_ac_dc_bus.jpg)

**add info on storage, pv, etc**

While the simulation tool will later analyze a multitude of operational modes of micro grids interconnected to an unreliable national grid, its main focus is currently to optimize the energy mix of an off-grid micro grid system. Later on, this OEM will pose the base case of the study.

The micro grid is designed as a hybrid micro grid with a fossil-fuelled generator, PV panels and storage. The technical specifications used can be edited in the input file and they can also undergo a sensitivity analysis. The underlying assumptions regarding component behaviour are mentioned below. The base case optimization can be performed either without regards to a minimal loading of the genset or including this minimal loading, leading to a higher computation time (40s vs 360 s).

Overall, following input data is utilized for the simulation:

* Demand profiles for multiple project locations (in Zambia)
* Weather data (irradiation, wind speed, temperature) of a location in Zambia
* Technical specifications of fossil-fuelled generator, PV and storage
* Costs of fossil-fuelled generator, PV and storage
* To be implemented: Distribution grid efficiency

The current micro grid system optimized by oemof can be visualized with the following flowchart: 

![Energy system flowchart - bus, flows, objects](https://github.com/smartie2076/simulator_grid-connected_micro_grid/blob/master/github_wiki/energysystem.jpg)



# Simulation of components

## Fossil-fuelled generators

## PV panels

## Storage
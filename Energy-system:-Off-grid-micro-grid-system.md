While the simulation tool will later analyze a multitude of operational modes of micro grids interconnected to an unreliable national grid, its main focus is currently to optimize the energy mix of an off-grid micro grid system. Later on, this OEM will pose the base case of the study.

Components of the system are diesel generators, PV panels and storage. Currently, all of these elements are highly simplified. In the course of adapting the tool to the requirements of the Zambia project, further details will be defined. Among this data will be:
* Demand profile for location in Zambia
* Weather data (irradiation, wind speed, temperature) of a location in Zambia
* Diesel generator with minimal load factor (optional: linear fuel consumption curve depending on load factor)
* Specified storage behaviour
* Specified PV panel bahaviour (in contrast to the current estimations based on pvlib and specific PV panel and inverter from the Sandia list)
* Optional: Distribution grid efficiency
* Cost data of the components in Zambia

The current micro grid system optimized by oemof can be visualized with the following flowchart: 

![Energy system flowchart - bus, flows, objects](https://github.com/smartie2076/simulator_grid-connected_micro_grid/blob/master/github_wiki/energysystem.jpg)

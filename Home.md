_Welcome to the simulator_grid-connected_micro_grid wiki!_

The **Open Electricity System Modelling and Optimization Tool (oesmot)**, based on python3, simulates an user-defined electricity supply system and performs an optimization of the system's capacities as well as a dispatch-optimization of the optimized assets, utilizing the Open Energy Modelling Framework ([Website](https://oemof.org/)) ([Code](https://github.com/oemof)). The system can be defined using:

* AC- and DC-demand
* Inverters and rectifiers connecting AC- and DC-bus
* Electricity storage system
* PV panels
* Wind plant
* Diesel generator
* Connection to a central electricity grid (optional: intermittent blackouts)
* Contraints: supply shortage, renewable share, stability constraint

A detailed description of all components defining an electricity system in oesmot is provided in [Definition of an electricity supply system](https://github.com/smartie2076/simulator_grid-connected_micro_grid/wiki/Definition-of-an-electricity-supply-system). Based on these components, 
exemplary electricity systems that can be simulated are:

* Fossil-fuelled micro grid
* Hybridized micro grid, utilizing PV, wind and/or storage
* Off- as well as on-grid micro grid
* Standalone solutions with low capacity (eg. SHS)
* Backup electricity supply systems ensuring reliable supply of consumers connected to weak grids

A description of these different electricity systems is provided in [Exemplary electricity supply systems](https://github.com/smartie2076/simulator_grid-connected_micro_grid/wiki/Exemplary-electricity-supply-systems). 

The features of the simulation tool can be summarized with:

* Multitude of [**input parameters**](https://github.com/smartie2076/simulator_grid-connected_micro_grid/wiki/Input-values).

* Each input parameter can be set as a **sensitivity parameter**. Multiple demand profiles are possible. 

* A set of [**configurations**](https://github.com/smartie2076/simulator_grid-connected_micro_grid/wiki/Configuration-file) can specify the simulation settings (in-/outputs, oemof settings)

* Additional cases (eg. additional components, main grid interconnection) can be defined utilizing the [internal oemof **component library**](https://github.com/smartie2076/simulator_grid-connected_micro_grid/wiki/Component-library:-oemof_generatemodel.py).

* **Fast computation** - the OEM takes 40 +/-5 seconds for a year with hourly values, while the dispatch analysis (without nonconvex flow) takes 19 +/-1 seconds. With a nonconvex flow (here: generator minimal loading) the dispatch optimization takes about 40 seconds, while the OEM takes as long as 360 seconds.

* **Restoring** previous simulation outputs and continuing sensitivity analysis without repeating previously performed optimizations.

* **Results** are saved in .csv file

The simulation results can be saved as .oemof files, and they are summarized in an .csv file.

![Flowchart of the micro grid simulation tool](https://github.com/smartie2076/simulator_grid-connected_micro_grid/blob/master/github_wiki/mg_tool_overview.png)

The following wiki is largely based upon the methodology chapter of Martha Hoffmann's master thesis:

* Martha M. Hoffmann: Optimizing the Design of Off-Grid Micro Grids Facing Interconnection with an Unreliable Central Grid Utilizing an Open-Source Simulation Tool, June 2019, Reiner Lemoine Institut and Technologische Universität Berlin

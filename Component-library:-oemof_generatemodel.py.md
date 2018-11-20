To ease the definition of the models cases, a library of the utilized buses and components for the oemof model was generated. By combining them, the cases analyze specific energy systems with equal input parameters. The connections to the energy system model of oemof are automatically created, when a function is called.

# Buses

* **bus_basic**(_micro_grid_system_): Creates basic fuel bus "bus_fuel" for the generator and the micro grids electricity bus "bus_electricity_mg".

* **bus_el_ng**(_micro_grid_system_): Creates electricity bus of national grid "bus_electricity_ng".

# Sources

* **fuel_oem**(_micro_grid_system, bus_fuel, experiment, total_demand_): Creates fuel source "source_fuel" for OEM, including variable costs (based on fuel price and combustion value) and renewable share. ATTENTION: May this lead to infeasible OEM, if generator has minimal load share?

* **fuel_fix**(_micro_grid_system, bus_fuel, experiment_): Creates fuel source "source_fuel" for fix capacity scenarios, ALWAYS without boundary condition of renewable share, as this can create infeasible scenarios.

* **shortage(micro_grid_system, bus_electricity_mg, sum_demand_profile, experiment)**: Creates source for shortages "source_shortage" including boundary conditions  for maximal unserved demand and the variable costs of unserved demand.

* **maingrid**(_micro_grid_system, bus_electricity_ng, price_electricity_main_grid, experiment_): Creates main grid electricity source "source_maingrid" with variable_costs (electricity price).

# Components

* **pv_fix**(_micro_grid_system, bus_electricity_mg, pv_generation_per_kWp, capacity_pv, experiment_): Creates PV generation source "source_pv" with fix capacity, using the PV generation profile per kWp (scaled by capacity) with variable costs.

* **pv_oem**(_micro_grid_system, bus_electricity_mg, pv_generation_per_kWp, experiment_): Creates PV generation source "source_pv" with for OEM, using the normed PV generation profile per kWp, investment costs and variable costs.
 
* **genset_fix**(_micro_grid_system, bus_fuel, bus_electricity_mg, capacity_fuel_gen, experiment_): Generates fossil-fueled genset "transformer_fuel_generator" with nonconvex flow (min and max loading), generator efficiency, fixed capacity and variable costs.

* **genset_oem**(_micro_grid_system, bus_fuel, bus_electricity_mg, experiment_):  Generates fossil-fueled genset "transformer_fuel_generator" for OEM with generator efficiency, investment and variable costs.

* **pointofcoupling_feedin_fix**(_micro_grid_system, bus_electricity_mg, bus_electricity_ng, capacity_pointofcoupling, experiment_): Creates point of coupling "pointofcoupling_feedin" with fixed capacity, convesion factor and variable costs for the feed into the national grid.


* **pointofcoupling_feedin_oem**(_micro_grid_system, bus_electricity_mg, bus_electricity_ng, experiment_): Creates point of coupling "pointofcoupling_feedin" for OEM, convesion factor, investment and variable costs for the feed into the national grid.

* **pointofcoupling_tomg_fix**(_micro_grid_system, bus_electricity_mg, bus_electricity_ng, cap_pointofcoupling, experiment_): Creates point of coupling "pointofcoupling_feedin" with fixed capacity, convesion factor and variable costs for the consumption from the national grid.

* **pointofcoupling_tomg_oem**(_micro_grid_system, bus_electricity_mg, bus_electricity_ng, experiment_): Creates point of coupling "pointofcoupling_feedin" for OEM, convesion factor, investment and variable costs for the consumption from the national grid.

* **storage_fix(micro_grid_system, bus_electricity_mg, capacity_storage, experiment)**:
        generic_storage = solph.components.GenericStorage(
            label                       = 'generic_storage',
            nominal_capacity            = capacity_storage,
            inputs={bus_electricity_mg: solph.Flow(
                nominal_value= capacity_storage*experiment['storage_Crate'],
                variable_costs=experiment['cost_var_storage']
                )},  # maximum charge possible in one timestep
            outputs={bus_electricity_mg: solph.Flow(
                nominal_value= capacity_storage*experiment['storage_Crate'],
                variable_costs=experiment['cost_var_storage']
                )},  # maximum discharge possible in one timestep
            capacity_loss               = experiment['storage_loss_timestep'],  # from timestep to timestep
            capacity_min                = experiment['storage_capacity_min'],
            capacity_max                = experiment['storage_capacity_max'],
            initial_capacity            = experiment['storage_initial_soc'],  # in terms of SOC? # todo check this point
            inflow_conversion_factor    = experiment['storage_inflow_efficiency'],  # storing efficiency
            outflow_conversion_factor   = experiment['storage_outflow_efficiency'])  # efficiency of discharge
        micro_grid_system.add(generic_storage)
        return micro_grid_system, bus_electricity_mg

* **storage_oem(micro_grid_system, bus_electricity_mg, experiment)**:
        generic_storage = solph.components.GenericStorage(
            label='generic_storage',
            investment=solph.Investment(ep_costs=experiment['cost_annuity_storage']),
            inputs                          = {bus_electricity_mg: solph.Flow()},
            outputs                         = {bus_electricity_mg: solph.Flow(
                variable_costs=experiment['cost_var_storage'])},
            capacity_loss                   = experiment['storage_loss_timestep'],  # from timestep to timestep
            capacity_min                    = experiment['storage_capacity_min'],
            capacity_max                    = experiment['storage_capacity_max'],
            inflow_conversion_factor        = experiment['storage_inflow_efficiency'],  # storing efficiency
            outflow_conversion_factor       = experiment['storage_outflow_efficiency'],  # efficiency of discharge
            invest_relation_input_capacity  = experiment['storage_Crate'],  # storage can be charged with invest_relation_output_capacity*capacity in one timeperiod
            invest_relation_output_capacity = experiment['storage_Crate'] # storage can be emptied with invest_relation_output_capacity*capacity in one timeperiod
        )
        micro_grid_system.add(generic_storage)
        return micro_grid_system, bus_electricity_mg

# Sinks

* **excess(micro_grid_system, bus_electricity_mg)**:
        # create and add excess electricity sink to micro_grid_system - variable
        sink_excess = solph.Sink(label="sink_excess",
                                 inputs={bus_electricity_mg: solph.Flow()})
        micro_grid_system.add(sink_excess)
        return micro_grid_system, bus_electricity_mg

* **demand(micro_grid_system, bus_electricity_mg, demand_profile)**:
        # create and add demand sink to micro_grid_system - fixed
        sink_demand = solph.Sink(label="sink_demand",
                                 inputs={bus_electricity_mg: solph.Flow(
                                     actual_value=demand_profile,
                                     nominal_value=1,
                                     fixed=True)})
        micro_grid_system.add(sink_demand)
        return micro_grid_system, bus_electricity_mg

* **feedin(micro_grid_system, bus_electricity_ng)**:
        # create and add demand sink to micro_grid_system - fixed
        sink_feedin_ng = solph.Sink(label="sink_demand",
                                 inputs={bus_electricity_ng: solph.Flow()})
        micro_grid_system.add(sink_feedin_ng)
        return micro_grid_system, bus_electricity_ng
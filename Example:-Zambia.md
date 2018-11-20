Following input values are used for simulating Micro Grids in Zambia:

* Demand profile: Profile provided by RLI (min, median, max)
* Weather data: from [https://www.renewables.ninja/](https://www.renewables.ninja/), country profile of Zambia, land area weighted, MERRA-2

## Cost data
        'price_fuel':                   1, 
        'combustion_value_fuel':        9.41, 
        'price_electricity_main_grid':  0.20,  

        'cost_annuity_pv':              cost_data.loc['annuity', 'PV'], # incl o&M (scaled per kWp!!)
        'cost_annuity_genset':          cost_data.loc['annuity', 'GenSet'], # incl o&M (scaled per kWh!!)
        'cost_annuity_storage':         cost_data.loc['annuity', 'Storage'], # incl o&M (scaled per kW!!)
        'cost_annuity_pcoupling':       cost_data.loc['annuity', 'PCoupling'],  # todo PC not implemented
        'cost_var_pv':                  cost_data.loc['var_cost', 'PV'], # per unit
        'cost_var_genset':              cost_data.loc['var_cost', 'GenSet'], # per unit
        'cost_var_storage':             cost_data.loc['var_cost', 'PV'], # per unit
        'cost_var_pcoupling':           cost_data.loc['var_cost', 'PCoupling'], # todo PC not implemented

## Technical parameters

        'storage_Crate':                1/6, 
        'storage_loss_timestep':        0,
        'storage_inflow_efficiency':    0.8, 
        'storage_outflow_efficiency':   1,
        'storage_capacity_min':         0.2, 
        'storage_capacity_max':         0.98,  
        'genset_efficiency':            0.58, 
        'genset_min_loading':           0.2, 
        'genset_max_loading':           1,  
        'efficiency_pcoupling':         0.98,


## Constraints

        'max_share_unsupplied_load':    0, 
        'costs_var_unsupplied_load':    10,
        'min_res_share':                0, 
        'distance_to_grid':             10 
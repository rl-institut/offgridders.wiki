There are numerous input values that have to be provided for the model. Most of those can be defined either as a constant value (_sensitivity_constants_)

        sensitivity_constants = {'variable_name':  constant value}

or as an interval (_sensitivity_bounds_), thus being subject of the sensitivity analysis:

        sensitivity_bounds = {'variable_name':     
            {'min': min_value,  'max': max_value,     'step': steplenght}}

# Cost Data

NOT INCLUDED IN INPUT DICTIONARY
* wacc = 0.05
* Cost data for PV, GenSet, Storage, PCoupling in terms of lifetime, CAPEX, annual OPEX, variable OPEX (variable costs).


        'cost_annuity_pv':              cost_data.loc['annuity', 'PV'], # incl o&M (scaled per kWp!!)
        'cost_annuity_genset':          cost_data.loc['annuity', 'GenSet'], # incl o&M (scaled per kWh!!)
        'cost_annuity_storage':         cost_data.loc['annuity', 'Storage'], # incl o&M (scaled per kW!!)
        'cost_annuity_pcoupling':       cost_data.loc['annuity', 'PCoupling'],  # todo PC not implemented
        'cost_var_pv':                  cost_data.loc['opex_var', 'PV'], # per unit # todo not implemented
        'cost_var_genset':              cost_data.loc['opex_var', 'GenSet'], # per unit # todo not implemented
        'cost_var_storage':             cost_data.loc['opex_var', 'PV'], # per unit # todo not implemented
        'cost_var_pcoupling':           cost_data.loc['opex_var', 'PCoupling'], # todo PC not implemented

# Other prices

        'price_fuel':                   10, # /unit
        'combustion_value_fuel':        9.41, # kWh/unit
        'price_electricity_main_grid':  0.20,  # todo not implemented

# Constraints

        'max_share_unsupplied_load':    0, #  factor
        'costs_var_unsupplied_load':    10, # /kWh
        'min_res_share':                0, # todo not implemented res share
        'distance_to_grid':             10 # todo not implemented distance_to_grid

# Blackouts

        'blackout_frequency':           7, #  blackouts per month
        'blackout_duration':            2, # hrs per blackout

# Storage

        'storage_Crate':                1/6, # factor (possible charge/discharge ratio to total capacity)
        'storage_loss_timestep':        0, # factor
        'storage_inflow_efficiency':    1, # factor
        'storage_capacity_min':         0.2,  # factor 1-DOD
        'storage_capacity_max':         0.98,  # factor
        'storage_outflow_efficiency':   0.8, #  factor
        'storage_initial_soc':          0.5, # factor

# Fossil-fueled generator

        'efficiency_generator':         0.58, #  factor


# PV System

The PV system generation per kWp be based on a calculation with pvlib or can be provided by input parameters. The definition is not part of the dictionary list of simulation parameters.

## Pure calculation
The pv system generation per kWp can be calculated based on Location

        location_name = 'Berlin'
        latitude = 50
        longitude = 10
        altitude = 34
        timezone = 'Etc/GMT-1'

and PV and inverter specifications. The specific module and inverter used can be chosen from the SANDIA list and already includes all technical parameters. 

        pv_composite_name = 'basic'
        surface_azimuth = 180
        tilt = 0
        module_name = 'Canadian_Solar_CS5P_220M___2009_'
        inverter_name = 'ABB__MICRO_0_25_I_OUTD_US_208_208V__CEC_2014_'

## Using input data (NOT IMPLEMENTED)

Alternatively, PV irradiation data, temperature coefficient and panel efficiency can be loaded.

        weatherfile = 'weather.csv' # including...???
        pv_efficiency = 0.16
        pv_temperature_coefficient = -0.04

# Point of Coupling (NOT IMPLEMENTED)

inverter inefficiency between highvoltage/mediumvoltage grid (maybe even split into feedin/feedfrom):

        'efficiency_pcoupling':         0.98

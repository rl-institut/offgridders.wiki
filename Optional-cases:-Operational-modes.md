Currently, following operational modes will be analyzed, mostly with capacities resulting from the [base case](https://github.com/smartie2076/simulator_grid-connected_micro_grid/wiki/Base-case:-Off-grid-micro-grid):

* Off-grid micro grid with fixed capacities
* Off-grid micro grid interconnecting to national grid (consumption)
* Off-grid micro grid interconnecting to national grid (consumption and feed-in)
* Optimal local capacities for off-grid site with national grid access

# General remarks regarding computation of parameters

## OEM of all components

Objective value of a OEM resulting in a optimal capacity for each component is the imaginary annual value of the timeframe analysed. To allow interpretation as a truly annual value, the objective value has to be corrected by:

        annuity = obj * 365/evaluated days

When saving the total demand, fuel consumtion or fuel expenditures to the results, the same adjustment has to take place. This allows the computation of the levelized electricity costs (LCOE) of the project:

        LCOE = annuity / (demand in timeframe * 365/evaluated days) = annuity / total annual demand

And of the net present value NPV:

        NPV = annuity * annuity factor

To include project development costs, it's annuity and NPV have to be added respectively.

## Partly OEM and dispatch analysis

When including components with fixed capacities in an OEM, ie. by 

* adding a fixed-capacity generator with load minimum 
* optimizing the capacities of a grid-tied micro grid with fixed point of common coupling

or when performing a dispatch analysis, in which all capacities are fixed, the investment costs of all capacities are not considered. They can not be influenced by the optimization process and thus exempted from calculations. A dispatch analysis thus finds the operation with the least marginal costs. To be able to compare the results later in-between cases, the fixed costs have to be added according to the concept of the analyzed case. This can mean:

* Adding capital costs of the point of common coupling according to it's capacity in case of OEM of an grid-tied micro grid

* Adding capital costs of the point of common coupling according to it's capacity in case of dispatch analysis of an interconnecting micro grid

* Adding capital costs of diesel generators to objective value of OEM with generator with minimal loading

# Off-grid micro grid with fixed capacities

# Off-grid micro grid interconnecting to national grid

This case analyses the dispatch the capacities in an implemented off-grid micro grid sized within the base case scenario. It takes into account blackout events. To eliminate the influence of blackouts on this case set both _blackout_duration_ and _blackout_frequency_ in the input list to 0. Two cases can be analyzed:

1) **Only electricity consumption**: 
An interconnection with the main grid only allows consumption from the national grid through the point of common coupling, as long as the grid is not subject to blackouts. 

2) **Electricity consumption and feed-in**:
An interconnection with the main grid  allows consumption from as well as feed-into the national grid through the point of common coupling, as long as the grid is not subject to blackouts. 

#  Optimal local capacities for off-grid site with national grid access

An optimization of backup-capacities of an off-grid site already connected to a blackout-ridden national grid is performed.
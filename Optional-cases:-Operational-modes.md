Intermediately, following operational modes will be analyzed:

* Interconnection of off-grid micro grid to national grid (consumption)
* Interconnection of off-grid micro grid to national grid (consumption and feed-in)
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




# Interconnection of off-grid micro grid to national grid

This case analyses the dispatch the capacities in an implemented off-grid micro grid sized within the base case scenario. It takes into account blackout events. To eliminate the influence of blackouts on this case set both _blackout_duration_ and _blackout_frequency_ in the input list to 0. Two cases can be analyzed:

1) **Only electricity consumption**: 
An interconnection with the main grid only allows consumption from the national grid through the point of common coupling, as long as the grid is not subject to blackouts. 

2) **Electricity consumption and feed-in**:
An interconnection with the main grid  allows consumption from as well as feed-into the national grid through the point of common coupling, as long as the grid is not subject to blackouts. 

#  Optimal local capacities for off-grid site with national grid access

An optimization of backup-capacities of an off-grid site already connected to a blackout-ridden national grid is performed.
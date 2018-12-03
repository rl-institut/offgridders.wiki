Intermediately, following operational modes will be analyzed:

* Interconnection of a off-grid micro grid to the national grid (consumption)
* Interconnection of a off-grid micro grid to the national grid (consumption and feed-in)
* Optimal local capacities for off-grid site with national grid access

# Interconnection of a off-grid micro grid to the national grid

This case analyses the dispatch the capacities in an implemented off-grid micro grid sized within the base case scenario. It takes into account blackout events. To eliminate the influence of blackouts on this case set both _blackout_duration_ and _blackout_frequency_ in the input list to 0.

## Point of common coupling allows electricity consumption

An interconnection only allows consumption from the national grid, as long as the grid is not subject to blackouts. 

## Point of common coupling allows electricity consumption and feed in

An interconnection allows consumption from as well as feed-into the national grid, as long as the grid is not subject to blackouts. 

#  Optimal local capacities for off-grid site with national grid access

An optimization of backup-capacities of an off-grid site already connected to a blackout-ridden national grid is performed.
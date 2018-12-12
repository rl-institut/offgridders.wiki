For the costs analysis ultimately governing the optimization and determining the solutions NPV and LCOE, a number of values have to be provided as input parameters (as always, these can be subject to sensitivity analyses). These values are utilized to calculate the annuity and variable costs used in oemof-optimizations. The costs evaluation takes place after the oemof-optimization itself and calculates annuity and variable operation costs of the project. 

# Input values

Costs ranging from variable costs per kWh, operational costs per year and investment costs are taken into account in the simulation tool. They are included through a large number of input values.

Financial values are:

* Fuel price (/l) combined with combustion value (kWh/l)
* Price of electricity from national grid
* Taxes (import tax)
* wacc used as discount factor
* Project lifetime

Further parameters are necessary for each cost component:

* Project (-)
* Grid extension (/km)
* Local distribution grid (-)
* PV panels (/kWp)
* Storage (/kWh)
* Fossil-fuelled generator (/kW)

The parameters specifying each of those components are

* Life time
* Operation and management costs per year
* Variable costs per kWh
* Investment costs

In this list, the costs of grid extension, local distribution grid and project costs are not specified by variable investment costs. Project investment costs further do not have a specified lifetime and only have to be payed once.

# Calculating annuities

To simplify this large amount of data and enable it's integration into the oemof framework, the fixed annuity of each component is calculated. This foremost includes the CAPEX value of a component:


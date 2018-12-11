Sometimes, a scenario analyzed by oemof needs additional constraints for a proper optimization result. As presented in [readthedocs](https://oemof.readthedocs.io/en/stable/_modules/oemof/solph/constraints.html) this could be as easy as limiting the total investment allowed. In other cases, more elaborate constraints have to be formulated.

In the case of this tool, a constraint defining minimal grid-stabilizing capacities (fossil-fulled generator, storage) was needed. The constraint has to be full-filled in every time step, but also accesses constants and optimized investment capacities. The procedure to add this customized constraint shall be described below.

## General structure of a constraint

Create a separate file "constraints_custom.py". Load pyomo library and define your constraint. Arguments submitted to the function are the model and  arguments specific to your constraint. Do not forget to describe your constraint for later use. 

        import pyomo.environ as po

        def stability_criterion(model, limit):
            ´´´
            Constraint description
            ´´´
            return model

General code, eg. extracting constant data from the model, will be placed right into the function _stability_criterion_. The rule itself will be placed into the subfunction _stability_rule_, with above mentioned arguments. The using the pyomo function **po.Constraints**, the _stability_rule_ is added to the model and thus the lp file for the optimization. 

        import pyomo.environ as po

        def stability_criterion(model, limit):
            
            # (1) general code 

            def stability_rule(model): 

                # (2) value definition

                return # (3) equation expressing constraint

            model.stability_criterion = po.Constraints(rule=stability_rule)

            return model

## Defining the constraint 

### Calling constant values from the component definitions

module.flows

### Calling flows from "module"

Flows between buses for each time step  can be called with 

        model.flow[bus1, bus2, t]

### Calling InvestmentFLow values from "module" (indirect)

Calling InvestmentFlows indirectly makes most sense, if a certain class of components/busses is subjected to the constraint and if you can not or do not want to group it's element.

I don't know how to explicitly call a value from a flow between given component 
"component_name" and bus "busname". Instead, I had to loop over all InvestmentFlow variables and check manually for those names. Probably not the most efficient thing to do...

        potential_kW_genset = 0
        if hasattr(model, "InvestmentFlow"):
            for i,o in model.InvestmentFlow.invest:
                if str(i)=='transformer_fuel_generator' and str(o)=='bus_electricity_mg':
                    if isinstance(model.InvestmentFlow.invest[i, o].value, int):
                        potential_kWh_genset +=model.InvestmentFlow.invest[i, o].value

Alternatively, I could check for the type of component and evaluate it - that way I would not need to add multiple generators. In case of MG with PCC this only makes sense when adding the grid availability value to it's parameter. Otherwise the stability constraint is always fullfilled.

            import oemof
            ...
            if isinstance(i, oemof.solph.network.Transformer)  and str(o)=='bus_electricity_mg':
                if isinstance(model.InvestmentFlow.invest[i, o].value, int):
                    potential_kW_genset_inverters += model.InvestmentFlow.invest[i,o].value

Possible classes are:

* oemof.solph.components.GenericStorage
* oemof.solph.network.Transformer
* oemof.solph.network.Source
* oemof.solph.network.Sink
* oemof.solph.network.Bus

### Calling values from "module" (direct)

To directly call values of flows from module, the constraint has to have the oemof-objects of component and bus **directly** as an argument. Then, calling their values is much easier (optional in investment-mode or fixed):

        if hasattr(model, "InvestmentFlow"): # genset capacity subject to oem
                if isinstance(model.InvestmentFlow.invest[genset, el_bus].value, int):
                    CAP_genset += model.InvestmentFlow.invest[genset, el_bus].value
        else: # genset capacity subject to oem
            if isinstance( module.flows[genset, el_bus].nominal_capacity, int):
                CAP_genset = module.flows[genset, el_bus].nominal_capacity


### The return value

## Including the constraint into the oemof-model

A constraint can be added to the oemof energysystem after adding all components and creating the model using solph:

         import constraints_custom as constraints
         ...
         micro_grid_system = solph.EnergySystem(timeindex=date_time_index)
         ... # Lenghly model description)
         model = solph.Model(micro_grid_system)

         limit=0.5
         constraints.stability_criterion(model, limit)

         model.solve(solver = solver)



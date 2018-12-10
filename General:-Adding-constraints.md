Sometimes, a scenario analyzed by oemof needs additional constraints for a proper optimization result. As presented in [readthedocs](https://oemof.readthedocs.io/en/stable/_modules/oemof/solph/constraints.html) this could be as easy as limiting the total investment allowed. In other cases, more elaborate constraints have to be formulated.

In the case of this tool, a constraint defining minimal grid-stabilizing capacities (fossil-fulled generator, storage) was needed. The constraint has to be full-filled in every time step, but also accesses constants and optimized investment capacities. The procedure to add this customized constraint shall be described below.

## General structure of a constraint

Create a separate file "constraints_custom.py". Load pyomo library and define your constraint. Arguments submitted to the function are the model and  arguments specific to your constraint. Do not forget to describe your constraint for later use. 

        import pyomo.environ as po

        def stability_criterion(model, stability_limit):
            ´´´
            Constraint description
            ´´´
            return model

General code, eg. extracting constant data from the model, will be placed right into the function _stability_criterion_. The rule itself will be placed into the subfunction _stability_rule_, with above mentioned arguments. The using the pyomo function **po.Constraints**, the _stability_rule_ is added to the model and thus the lp file for the optimization. 

        import pyomo.environ as po

        def stability_criterion(model, stability_limit):
            
            # general code 

            def stability_rule(model): 

                # value definition

                return value >= stability_limit * demand

            model.stability_criterion = po.Constraints(rule=stability_rule)

            return model

## Calling constant values from the component definitions

## Calling flows

## Calling investment variables

## Including the constraint into the oemof-model


         import constraints_custom as constraints


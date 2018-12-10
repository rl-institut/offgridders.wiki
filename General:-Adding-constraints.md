Sometimes, a scenario analyzed by oemof needs additional constraints for a proper optimization result. As presented in [readthedocs](https://oemof.readthedocs.io/en/stable/_modules/oemof/solph/constraints.html) this could be as easy as limiting the total investment allowed. In other cases, more elaborate constraints have to be formulated.

In the case of this tool, a constraint defining minimal grid-stabilizing capacities (fossil-fulled generator, storage) was needed. The constraint has to be full-filled in every time step, but also accesses constants and optimized investment capacities. The procedure to add this customized constraint shall be described below.

1) Creating separate file "constraints_custom.py"

Load pyomo library and define your constraint. Arguments submitted to the function are the model and  arguments specific to your constraint:

        import pyomo.environ as po

        def stability_criterion(model, stability_limit):
            return model

Do not forget to describe your constraint for later use. General code, eg. extracting constant data from the model, will be placed right into the function _stability_criterion_. The rule itself will be placed into the subfunction _stability_rule_, with above mentioned arguments:

        import pyomo.environ as po

        def stability_criterion(model, stability_limit):
            ´´´
            Constraint description
            ´´´
            # general code 

            def stability_rule(model): 
                # value definition
                return value >= stability_limit * demand

            model.stability_criterion = po.Constraints(rule=stability_rule)

            return model


2) Including constraint in model
`
import constraints_custom as constraints
`

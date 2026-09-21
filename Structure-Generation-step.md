Generation step is the step of the chunk generation in which the structure generates. It controls the order in which the structure is placed together with the terrain features, for example whenever the structure is placed before or after the trees and ores.

You can change the step in the [specific structure settings](specific-structure-settings) in the "Generation step" option. The vanilla steps in their order are:

* `raw_generation`
* `lakes`
* `local_modifications`
* `underground_structures`
* `surface_structures`
* `strongholds`
* `underground_ores`
* `underground_decoration`
* `fluid_springs`
* `vegetal_decoration`
* `top_layer_modification`

Most of the structures use the `surface_structures` or `underground_structures` step.

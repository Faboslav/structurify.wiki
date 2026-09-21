Terrain adaptation is the type of terrain adaptation used for the structure, it controls how the terrain around the structure is changed to fit the structure.

You can change the terrain adaptation in the [specific structure settings](specific-structure-settings) in the "Terrain adaptation" option. The vanilla types are:

* `none`: The terrain is not changed, the structure is placed as it is.
* `bury`: The terrain is filled around the structure, used by the trail ruins.
* `beard_thin`: The terrain is raised under the structure with a thin "beard", used by villages and pillager outposts.
* `beard_box`: The terrain is raised under the whole structure bounding box, used by the ancient city.
* `encapsulate`: The terrain is filled around the whole structure bounding box, used by the trial chambers.

Terrain adaptation is useful for structures which generate floating or with holes under them, for example when a datapack structure uses `none`, the `beard_thin` will give it a proper ground.

Placement attempts is the number of positions tried when placing a structure within its placement region. When the structure cannot generate at its original position (for example due to unsuitable biomes or failed checks), additional deterministic positions within the same region are tried and the first valid one is used.

* `1` - vanilla behavior, only the original position is tried
* `> 1` - failed structures get additional chances to generate

This is useful in combination with the [flatness check](structure-flatness-check), [biome check](structure-biome-check) or [overlap prevention](structure-overlap-prevention), since the checks skip the generation of structures which would otherwise generate. With more placement attempts the skipped structures can generate somewhere else in the same region, so the amount of structures in the world stays roughly the same.

Placement attempts only work for structure sets with the random spread placement, which is the placement used by most of the structure sets.

This feature is experimental. You can change this value in the [Structure sets settings](https://github.com/Faboslav/structurify/wiki/structure-sets-settings).

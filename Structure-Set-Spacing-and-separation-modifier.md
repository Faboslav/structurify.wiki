Global spacing and separation modifier is a multiplier applied to the spacing and separation of every structure set at once, it is the easiest way to make all structures more rare or more common.

When different from default value of 1.0, each structure set will be either more concentrated or more spread out.

* `< 1.0` - more concentrated
* `= 1.0` - unaffected
* `> 1.0` - more spread out

For example, with the modifier set to 2.0, the vanilla villages with spacing of 34 and separation of 8 will generate with spacing of 68 and separation of 16.

The modifier has to be enabled with the "Enable global spacing and separation modifier" toggle first. You can change these values in the global settings of the [Structure sets settings](https://github.com/Faboslav/structurify/wiki/structure-sets-settings).

## Overriding the modifier for specific structure set
Specific structure set can be excluded from the modifier with the "Override global settings" toggle in its settings, its own [spacing and separation](structure-set-spacing-and-separation) values are then used instead.

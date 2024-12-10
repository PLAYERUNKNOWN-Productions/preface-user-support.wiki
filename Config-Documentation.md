The intent of this page is to document interesting and/or useful configs that are not useful _enough_ to warrant their own pages. 

All current configuration files are located in the **/melba_config** within the install directory.

## planet.sql

Seems to control, to some extent, the generation parameters for the world.

* **mean_radius** : Altering this value adjusts the planet size - the value is in meters. The base value is 6371000. Note that the height/frequency of elevation changes and the density of rocks/trees/etc seem to be based on the default value - shrinking the planet will result in more severe elevation changes/denser ground clutter, while enlarging it will result in a large flat empty sphere.
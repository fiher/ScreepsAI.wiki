If you want to add a new role and you want it to be spawned you will need to create a `Role` class

A `Role` class you will notice has `getPriority`, `getName`, `getBuild`, `getMaximum` and `work` functions. Those are mandatory. There isn't any class for them to extend as in JS there isn't really benefit of doing it.

I am open to arguments on that one!!

If you want your `Role` class to be noticed and taken into account in the `Spawning` code and then calling `work` function, then you need to do 2 things
   - Add your role in `CreepsConfig.constructor()` as the rest Roles are. This defines what will be called when a creep with that role is found and needs its code to be run.
   - Add your role in `RepositoryCreeps.constructor()`. This file keeps the roles and is used for spawning and getting priorities and everything for the `ControllerSpawn`

Quick Answer - I am still having some `CreepController*` files which were there before the `Role` ones and this is why I still need the mapping in `ConfigCreeps` and I can't just use the one in `RepositoryCreeps`

I am working on changing this. If it is already changed and this wiki page is not updated - please let me know.